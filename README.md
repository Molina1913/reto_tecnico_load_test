# PRUEBA DE CARGA: Servicio de Login

## Tecnologías utilizadas:
- k6 v1.3.0
- Sistema operativo: Windows
- Formato CSV para datos de entrada

## Instrucciones para ejecutar:

1. Clona el repositorio:
   git clone https://github.com/Molina1913/reto_tecnico_load_test.git
   cd login-test-k6

2. Instala k6 si no lo tienes:
   Ver instrucciones en: https://k6.io/docs/getting-started/installation/

3. Ejecuta el test:
   k6 run script.js

4. Verifica los resultados en consola o en el archivo `results.json` si usaste `--out`.

## Estructura:
- script.js: Script principal de la prueba
- users.csv: Archivo con usuarios y contraseñas
- conclusiones.txt: Resultados de la prueba
