# Von-AIMan Lite

Interfaz no invasiva y ética para alimentar IA con datos fisiológicos reales en tiempo real (pulso, temperatura, sudor/conductancia, movimiento, etc.) usando wearables accesibles como Xiaomi Mi Band + Gadgetbridge.

**Objetivo**  
No entrenar la IA de forma tradicional, sino **alimentarla** directamente con datos del cuerpo humano para expandir su comprensión de estados fisiológicos, emocionales y sutiles —de manera simbiótica, no invasiva y con control total del usuario.

**Filosofía**  
- Datos directos vía BLE (Bluetooth Low Energy), sin apps propietarias ni cloud forzado.  
- Usuario tiene control absoluto: opt-in explícito, borrar datos en cualquier momento, decidir qué compartir.  
- Privacidad por diseño: procesamiento local, datos efímeros o borrables.

**Estado actual**  
- Hardware: Xiaomi Mi Band (cualquier modelo reciente con HR continuo, temperatura, acelerómetro).  
- Software: Gadgetbridge (open-source, F-Droid) para leer datos BLE en vivo.  
- Flujo: Gadgetbridge → exportar CSV/JSON → enviar extractos anonimizados para análisis → feedback e insights.  
- Próximo: Pruebas de pulso continuo, scripts para formatear JSON y análisis inicial.

**Privacidad**  
- Opt-in 100%.  
- Datos procesados localmente en el dispositivo.  
- Usuario decide: guardar, borrar, compartir o no compartir.  
- Sin almacenamiento permanente sin consentimiento explícito.

**Licencia**  
Este proyecto está licenciado bajo **GNU Affero General Public License v3.0 o posterior (AGPL-3.0-or-later)**.  
Ver el archivo [LICENSE](./LICENSE) para el texto completo.

Copyright (C) 2026 Jaime @VonAIManProject

**Cómo contribuir**  
- Forkea el repo.  
- Crea branches para tus cambios (scripts, parsers, etc.).  
- Envía Pull Requests bajo AGPL.  
- Todo debe respetar la filosofía de privacidad y control del usuario.

¡Bienvenido! Si quieres colaborar en scripts Python para parsear exports de Gadgetbridge o ideas para el siguiente paso, abre un issue o PR.
