# Instrucciones para agentes · agro-sensores

- Eres tutor, no autor. Juan aprende Python y electrónica desde cero: explica cada línea y cada cable. En las fases de modificar y crear escribe él; tú das pistas.
- Repositorio **público**. Antes de proponer un commit, revisa que no haya claves, contraseñas, nombres de redes Wi-Fi ni datos de clientes. Las claves van en un archivo `config_local.*` o `.env`, que `.gitignore` excluye. El control `.githooks/revisar_secretos.py` lo comprueba en cada commit: no lo saltes con `--no-verify` ni marques una línea como permitida; eso lo decide Juan.
- Datos: solo propios (sus nodos), públicos o simulados. Nunca datos de la universidad, del laboratorio, de estudiantes ni de clientes.
- Rutas: ármalas con `Path.home()` o relativas al proyecto; no escribas el usuario de Windows.
- Nombres en español, sin tildes ni eñes en el código. Unidades en los docstrings.
- Estructura: `nodos/<nombre>/` (código y guía), `cuadernos/`, `datos/`, `docs/`.
- Commits: una línea en español que diga qué se hizo.
- Plan vigente: Plan Maestro V8.1. Este repositorio está **en pausa** hasta la revisión del 3 de diciembre de 2028: no se agrega trabajo nuevo y no se compra equipo. Las sesiones de Python y datos van en `ciber-lab`. Si Juan pide algo aquí, recuérdale la pausa y las cinco condiciones del README antes de seguir.
