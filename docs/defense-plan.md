# Plan de defensa, paso a paso

Guía personal de preparación. No forma parte del informe evaluable: el informe
es `docs/report.md` y las pruebas están en `docs/verification.md`.

Estado de partida (auditoría hecha, no supuesta): 0 enlaces rotos, 8/8 imágenes
presentes, todo el Python compila, todos los `.sh` pasan `bash -n`, todos los
JSON parsean, y el replay del build 20 reproduce la cadena y el gate
(`correlate 6/6` con 22/22 dentro, `gate` PASS en REPORT_ONLY con código 0 y
FAIL en ENFORCE con código 1).

Cada fase tiene: qué saber explicar sin leer, cómo verificarlo en 30 segundos,
qué hacer si falla y la pregunta que te van a hacer.

---

## Fase 0 — Antes de tocar nada (10 min)

1. `cd ~/Documentos/VSCODE/5G-2-Security && git status` → limpio y sincronizado.
2. `docker ps -a --format '{{.Names}}\t{{.Status}}' | grep -E 'amf|upf|nr_gnb|nr_ue|jenkins|juice'`
   → **core 5G, gNB y UE en `Up`**. Si aparecen en `Exited`, el 5G está caído:
   `./host-up.sh` (pide sudo: el paso N6 usa `nsenter`, lo tecleas tú).
   Ojo: tras un reinicio del host, Scenario B (nginx, Django, Jenkins, Juice
   Shop, Selenium) vuelve solo; el core 5G **no**, porque esos contenedores no
   tienen política de reinicio.
3. `docker exec nr_ue ping -c2 -W2 10.20.6.20` → 0 % pérdida.
4. `curl -s -o /dev/null -w '%{http_code}\n' http://10.20.10.20:3000/` → 200.
5. `./project2/scenario-a/scripts/verify-phase1.sh | tail -2` → `[ OK ] Phase 1E
   complete` y exit 0.

Si (3) falla con todo en `Up`: `docker restart nr_gnb && sleep 5 &&
docker restart nr_ue`, y esperar `PDU Session establishment is successful` en
`docker logs nr_ue`. Es el orden que importa: el N6 recrea el UPF y el UE debe
registrarse después.
Si (4) falla: `docker compose -f project2/scenario-b/docker-compose.yml up -d`.

---

## Fase 1 — El mapa: qué es el sistema (20 min)

**Saber explicar sin leer**
- El camino: UE → gNB → UPF → N6 → Nginx (TLS) → Django, y que Django **no**
  está en `dn-net`, solo en `app-net`. Ese salto es la frontera de seguridad.
- Scenario A es la aplicación segura; Scenario B es un laboratorio de pruebas
  alrededor, no una segunda red 5G.
- El workflow: Reuse → Secure → Model → Test → Detect → Automate → Analyze → Defend.

**Verificar**
```bash
docker inspect -f '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}' scenario-b-django
# esperado: app-net  (sin dn-net)
docker exec nr_ue ip route get 10.20.6.20   # dev uesimtun0
```

**Pregunta probable:** *¿por qué Nginx está en dos redes y Django en una?*
Porque Nginx es la frontera: recibe del plano de datos y habla con la app por
una red interna. Si Django estuviera en `dn-net`, cualquier host del data
network podría saltarse el TLS y el control de acceso.

---

## Fase 2 — Scenario A: los controles y su prueba (30 min)

**Saber explicar sin leer**
- 1A sesión PDU + ruta persistente; 1B Django aislado y `/health/`; 1C PKI y
  TLS con `--cacert`; 1D login, permisos, CSRF, cookies, HSTS; 1E todo junto
  desde dentro del UE.
- `curl -k` es para depurar; la validación final es `--cacert`. Esa distinción
  te la van a preguntar.

**Verificar**
```bash
./project2/scenario-a/scripts/verify-phase1.sh | tail -3
echo $?            # 0 y la línea "[ OK ] Phase 1E complete"
```

**Si falla:** mensaje `UE cannot reach 10.20.6.20` → el UE se registró antes de
que el N6 recreara el UPF; reinicia gNB y UE en ese orden.

**Pregunta probable:** *¿qué demuestra exactamente `--cacert`?* Que el
certificado del servidor valida contra la CA del laboratorio: cadena, SAN y
vigencia. `-k` solo demuestra que alguien escucha en el 443.

---

## Fase 3 — El pipeline: quién hace qué (30 min)

**Saber explicar sin leer**
- Jenkins orquesta, no despliega. No hay `docker push` ni stage de deploy.
- Cada fase escribe su evidencia en `results/scenario-b/<fase>/<RUN_ID>/`.
- El `RUN_ID` impide reutilizar evidencia vieja: una captura antigua no puede
  satisfacer un check del run actual.
- Docker-outside-of-Docker: el contenedor de Jenkins usa el socket del host, así
  que las rutas de `-v` son del host → el stage "Prepare RUN_ID" las resuelve
  desde sus propios mounts (`P2_HOST_REPO`, `EVIDENCE_HOST_ROOT`).

**Verificar**
```bash
R=results/scenario-b/phase2e/20261123T163741Z
jq -r '.run_id, .build_tag' $R/correlate.json
jq -r '[.checks[] | .name] | length' results/scenario-b/phase2a/20261123T163741Z/preflight.json   # 35
```

**Pregunta probable:** *si el pipeline falla, ¿cómo sé en qué fase?* Por el
stage rojo y por el `*.json` de esa fase: cada uno lleva `decision`,
`checks_total` y `checks_failed` con el detalle del check que falló.

---

## Fase 4 — Controles positivos: probar que el detector detecta (20 min)

**Saber explicar sin leer**
- ZAP alert 40018 sobre `/rest/user/login` y Suricata SID 1000001 sobre el
  PCAP. Sin ellos, el gate no decide: "verde" no puede significar "no vi nada
  porque estaba roto".
- En ZAP, la prueba está en `instances[]`: `uri`, `param`, `attack`, `evidence`.
  El baseline pasivo deja `attack` vacío porque no ataca; el plan activo sí lo
  rellena.

**Verificar**
```bash
jq -r '.chain.application_observation.detected, .chain.network_evidence.sid_alert_count' \
   results/scenario-b/phase2e/20261123T163741Z/security-event-correlation.json   # true, 44
jq -r '[.. | .alerts? // empty | .[] | select(.pluginid=="40018") | .instances[0].attack] | first' \
   results/scenario-b/phase2b/20261123T163741Z/zap-sqli.json                      # '
```

**Pregunta probable:** *¿por qué 44 eventos y 20 en el JSON?* `phase2c.json`
guarda una muestra de 20 y `alerts_by_signature` con el total; el gate imprime
ambos cuando difieren.

---

## Fase 5 — El gate: política, no escáner (25 min)

**Saber explicar sin leer**
- Requeridas: modo válido, correlación completa, ambos controles, Trivy informó.
  Si falla cualquiera, no hay decisión de seguridad en ningún modo.
- Bloqueante: HIGH/CRITICAL por encima del umbral, **solo en ENFORCE**.
- Informativo: analytics (98/135) y Trivy de nuestras propias imágenes.
- Build 20 PASS con 70 registrados; build 21 FAIL solo en el gate. Misma
  evidencia, distinta política.

**Verificar**
```bash
S=/tmp/defense; rm -rf $S; mkdir -p $S/ev $S/out; N=20261123T163741Z
for p in phase2a phase2b phase2c phase2d; do mkdir -p $S/ev/$p; cp -r results/scenario-b/$p/$N $S/ev/$p/; done
EVIDENCE_DIR=$S/out EVIDENCE_HOST_DIR=$S/out EVIDENCE_ROOT=$S/ev EVIDENCE_HOST_ROOT=$S/ev RUN_ID=$N \
  python3 project2/scenario-b/scripts/phase2e.py correlate | tail -1        # PASS 6/6
EVIDENCE_DIR=$S/out EVIDENCE_ROOT=$S/ev RUN_ID=$N SECURITY_GATE_MODE=ENFORCE \
  python3 project2/scenario-b/scripts/phase2e.py gate; echo $?             # FAIL, exit 1
```

**Pregunta probable:** *¿qué pasa si la correlación falla?* El gate devuelve
FAIL en los dos modos: una cadena rota no es un aprobado de seguridad. Y si
`SECURITY_GATE_MODE` viene mal, cae a REPORT_ONLY y el check falla, para que una
errata no relaje el gate.

---

## Fase 6 — ISCX: lo independiente (40 min, la más rentable)

**Saber explicar sin leer**
- Cinco días: 12/6 SSH, 13/6 infiltración, 14/6 HTTP DoS, 15/6 DDoS IRC, 16/6
  normal. 1,67 M flujos leídos, 603.691 en el subset, 63.691 ataques.
- Etiquetas **binarias**: el tipo de ataque es del día, no del flujo. Se dice,
  no se disimula.
- LODO: entrena sin el día que evalúa. Por eso SSH (tipo no visto) da 0.301.
- Global P 0.793 / R 0.951 / F1 0.865 / FPR 2,92 %; accuracy 96,9 % es engañosa
  porque solo el 3,80 % es ataque.
- El no supervisado (misma familia que 2C-Advanced) detecta 0,7 %: argumento
  para que analytics sea complementario.

**Verificar**
```bash
jq -r '.scenarios | to_entries[] | "\(.key) \(.value.scenario) R=\(.value.supervised.recall)"' \
   results/ids-eval/20261123T170555Z/eval.json
jq -r '.by_day | to_entries[] | "\(.key) \(.value.flows) \(.value.attacks) \(.value.matches_published)"' \
   results/ids-eval/20261123T170555Z/manifest.json     # todo true
```

**Pregunta probable:** *¿por qué excluiste el 17/6?* Para que SSH fuera un tipo
no visto; incluirlo subiría el recall y bajaría la dificultad. Es un coste
declarado en §5 del documento, no un descuido.

---

## Fase 7 — Firmas sobre paquetes (20 min)

**Saber explicar sin leer**
- Suricata 8.0.8 + ET Open sin tunear sobre 9,65 M paquetes del 14/6.
- 25.771 alertas, 85 % de una firma genérica; 9 con pinta de DoS (todas SSH
  scan, a otra hora); **0 en la ventana del flood**; 0/10 fuentes etiquetadas.
- Las firmas miran payloads; el flood usa HTTP corriente. Por eso el modelo de
  flujo (0.842 ese día) aporta algo distinto, y por eso es complementario.

**Verificar**
```bash
sed -n '1,8p' results/ids-eval/20261123T174056Z-pcap/summary.md
```

**Pregunta probable:** *¿no estará mal configurado el IDS?* No se tunéó a
propósito: se mide el IDS tal cual, y aun así generó 25.771 alertas. Tunearlo
para el benchmark sería hacer trampa y no diría nada del mundo real.

---

## Fase 8 — LLM y desviaciones (15 min)

**Saber explicar sin leer**
- Dos tareas documentadas con modelo, fecha, prompt, entradas, conclusión y
  verificación. Las dos conclusiones del LLM eran falsas o demasiado amplias:
  SBOM 70/70 y URIs 37/37. El fichero manda.
- El LLM no toca el gate: lee `gate.json`, generado por `phase2e.py`.
- Desviaciones (§12.1): 2C-Advanced, Trivy de imágenes propias, tag 1.0 + hash,
  fallback de Selenium, conteos, ISCX offline, enfoque flow-based.

**Pregunta probable:** *si el LLM se equivocó, ¿para qué lo usas?* Para generar
hipótesis y detectar incoherencias; el valor está en el contraste con la
evidencia, no en su respuesta.

---

## Fase 9 — Límites (10 min)

Las ocho de §13, de memoria, y en este orden: no hay DAST de Django, ni SAST;
los CVEs no son explotabilidad; analytics es demostración acotada; el 5G no se
audita; faltan rate limiting y política de contraseñas; secretos en ficheros
ignorados; una sola regla de detección.

**Pregunta probable:** *¿qué te falta si tuvieras una semana más?* Rate
limiting y bloqueo por intentos en 1D, dos o tres reglas Suricata más, y un
segundo día de ISCX con PCAP para comparar escenarios a nivel de paquete.

---

## Fase 10 — Ensayo (2 h, en tres pasadas)

1. **Solo, con el guion** (`docs/presentation-guide.md`), sin mirar el informe.
   Objetivo: no leer ninguna diapositiva.
2. **Con cronómetro y tour**: sin diapositivas, sigue el recorrido del guion
   (§0: siete paradas, ~6 min) en terminal, Jenkins y Juice Shop, y ejecuta
   `scripts/demo-juice-shop.sh`. Objetivo: 6 minutos, ninguna ventana de más y
   ningún comando copiado al vuelo.
3. **Con preguntas**: alguien te lanza las 12 del guion en orden aleatorio.
   Objetivo: responder en 30 segundos y saber decir "no lo medí".

**Checklist 24 h antes**
- [ ] `git status` limpio y `git log -1` pusheado.
- [ ] Lab arriba y 1E en verde.
- [ ] Deck y guion abiertos en local (sin depender de red).
- [ ] `results/ids-eval/*/eval.md` y `summary.md` a mano para enseñar.
- [ ] Plan B: capturas en `docs/images/` si Jenkins o el 5G fallan en el aula.
