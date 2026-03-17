# Corrector oral de español

## Qué hace
Recibe el audio de una producción oral en español, lo transcribe,
genera un informe de corrección completo en PDF y lo envía al alumno
por email. Todo en menos de 10 minutos.

## Input
- Archivo de audio (.m4a, .mp3, .wav, .ogg)
- Email del alumno

## Output
PDF con cuatro secciones:
- Transcripción original
- Sugerencia de texto corregido
- Análisis de errores (gramática, léxico, conectores)
- Valoración general con nivel estimado

## Cómo funciona
1. El alumno envía el audio por email
2. El agente lo detecta, transcribe y genera el informe
3. El profesor revisa antes de enviar (checkpoint humano)
4. El PDF llega al alumno con el correo del profesor

## Tecnología
Whisper (transcripción) + Claude (análisis) + fpdf2 (PDF) + SMTP

## Probado en
Centro de Lenguas Modernas, Universidad de Granada — nivel C1/C2

## Precio
Consultar según volumen de alumnos
