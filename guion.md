# Guion - Agentes AI en Entornos Inteligentes

**Duracion:** 10 minutos  
**Ponentes:** [Tu nombre] + Victor  
**Fecha:** 15 de abril, 2026  
**Lugar:** Universidad Tecnologica de Panama

---

## SLIDE 1 — PORTADA (0:00 - 0:20)

**[TU]**

Buenos dias a todos. Hoy vamos a hablarles de algo que cambia dia a dia: los agentes AI en entornos inteligentes.

 Yo soy [tu nombre] y conmigo esta Victor. Vamos a dividir esta charla en dos partes: primero, hacia donde va el futuro de los agentes y como van a convivir con nosotros. Despues, les mostraremos lo que estamos construyendo en nuestra tesis en la UTP.

---

## SLIDE 2 — AGENDA (0:20 - 0:40)

**[VICTOR]**

 Arranquemos con nuestro roadmap. Parte 1: el futuro de los agentes AI en entornos inteligentes, la brecha que existe hoy y hacia donde vamos. Parte 2: nuestro proyecto de tesis, lo que estamos probando en el laboratorio de la UTP con Home Assistant, MCPs y OpenClaw. Vamos alla.

---

## SLIDE 3 — LA REVOLUCION DE LOS AGENTES (0:40 - 1:40)

**[TU]**

 Si nos damos cuenta, los ultimos 4 meses han sido absolutamente insanos para el mundo de los agentes AI. No estamos hablando de cambios graduales — estamos hablando de un salto que redefine lo que es posible. Modelos que razonan, agentes que toman decisiones autonomas, herramientas que se conectan entre si de formas que hace un ano eran ciencia ficcion. La velocidad de cambio es tal que lo que aprendiste el mes pasado probablemente ya esta desactualizado. Y lo interesante no es solo que los agentes son mas capaces — es que estan empezando a operar en capas que antes eran exclusivamente humanas.

---

## SLIDE 4 — OPENCLAW + ANTHROPIC (1:40 - 2:30)

**[VICTOR]**

 Dos ejemplos concretos. OpenClaw — si no lo han seguido, es un hito enorme para el ecosistema abierto de agentes. Y por otro lado, Anthropic consolidando su posicion con modelos como Claude que cada vez entienden mejor el contexto, las herramientas, y las intenciones del usuario. Lo importante aca no es quien gana — es que el ecosistema se esta consolidando. frameworks como LangChain, CrewAI, AutoGen, y cada vez mas opciones especificas. La pregunta no es si los agentes van a ser ubícuos — es cuando, y con que framework. Y mi apuesta es que los frameworks que ganen seran los que entiendan que el agente tiene que vivir en el entorno, no solo en una ventana de chat.

---

## SLIDE 5 — FRAMEWORKS DEL FUTURO (2:30 - 3:10)

**[TU]**

 Hablando de frameworks,  cual va a dominar? Hoy tenemos LangChain, CrewAI, AutoGen, y decenas mas. Pero los frameworks que realmente van a dominar el futuro son los que entiendan algo fundamental: el agente no puede ser solo digital. No puede vivir solo en un navegador o en una terminal. Tiene que entender tu entorno — tu casa, tu oficina, tus rutinas. Ese es el siguiente salto. El framework que gane sera el que conecte lo digital con lo fisico de forma transparente para el usuario.

---

## SLIDE 6 — ANALFABETISMO AI (3:10 - 4:00)

**[VICTOR]**

 Pero aqui viene la realidad cruda. Nosotros los que estamos inmersos en este mundillo sentimos que todo el mundo sabe lo que es un agente, que todo el mundo usa AI avanzada. Pero la verdad es esta: menos del 1% de la poblacion mundial sabe que es un agente. Menos del 1%. Y no solo gente fuera de tecnologia — muchos profesionales de tech no entienden realmente que es un agente. Poner a una persona normal frente a Opus 4.6 en Claude Code es como pedirle que hable en chino. No es accesible. No es intuitivo. Y eso es un problema enorme. La brecha entre lo que la tecnologia puede hacer y lo que la gente realmente usa es gigantesca.

---

## SLIDE 7 — HIPOTESIS: AGENTES EN EL ENTORNO (4:00 - 5:00)

**[TU]**

 Y de ahi sale nuestra hipotesis central: los agentes van a vivir en nuestros entornos. No vamos a tener que "abrir una app" o "escribir un prompt". El agente va a estar ahi, en tu casa, entendiendo como habitas, tus rutinas, tus patrones. Se va a integrar de tal forma que llegara el punto en que ni te acuerdes de que vives junto a agentes. Es como la electricidad — no piensas "voy a usar electricidad", simplemente enciendes la luz. Los agentes seran lo mismo: transparentes, omnipresentes, invisibles. Esa es la unica forma de cerrar la brecha del 1%. Y eso es exactamente lo que estamos construyendo en nuestra tesis.

---

## SLIDE 8 — TRANSICION: DE LA TEORIA A LA PRACTICA (5:00 - 5:20)

**[VICTOR]**

  Bien, ahora vamos de la teoria a la practica. Todo ese futuro que acabamos de pintar — nosotros lo estamos construyendo ahora. Les presentamos nuestro proyecto de tesis.

---

## SLIDE 9 — INFRAESTRUCTURA (5:20 - 6:00)

**[TU]**

 Estamos trabajando en un laboratorio de la Universidad Tecnologica de Panama. Tenemos un server con 2 NVIDIA 5060 Ti de 16GB cada una y 256GB de RAM. Esto no es un simulador en la nube — es hardware real, corriendo modelos locales, en un entorno controlado. Y por que esto es importante? Porque el futuro de los agentes en entornos inteligentes implica procesamiento local, baja latencia, y privacidad. No puedes depender de la nube para que tu casa funcione.

---

## SLIDE 10 — HOME ASSISTANT + MCPS + RAGS + OPENCLAW (6:00 - 8:30)

**[VICTOR]**

 El nucleo de nuestro proyecto es Home Assistant — un sistema operativo open source para construir entornos inteligentes. Pero no lo usamos como un simple hub de IoT. A traves de Tools, MCPs — que son Model Context Protocol, la forma en que los agentes se conectan con herramientas externas —, RAGs para recuperar informacion contextual, y mas, el agente puede literalmente interactuar, entender, y practicamente vivir contigo.

**[TU]**

 Sabe cuando llegas a casa, sabe que te gusta la temperatura, puede anticipar que necesitas antes de que lo pidas. Y si a esto le sumamos OpenClaw — que es exactamente lo que estamos haciendo — el proyecto se vuelve realmente potente. OpenClaw le da al agente capacidades de accion mas ricas, mas autonomia, y mas conexion con el entorno fisico. Estamos estudiando especificamente como es esa interaccion: Humano → Agente → Entorno. Como se comunican, como el agente media entre la persona y su espacio, y como eso mejora la vida cotidiana.

---

## SLIDE 11 — CIERRE (8:30 - 10:00)

**[TU]**

 Para resumir: el futuro de los agentes no es mas pantallas, no es mas prompts. Es agentes viviendo en nuestros entornos, entendiendo como habitamos, haciendo nuestra vida mas facil de forma invisible. La brecha del 1% se cierra cuando la tecnologia se vuelve tan natural que dejas de notarla.

**[VICTOR]**

 Y nosotros estamos ahi, construyendo ese futuro desde la UTP, con hardware real, open source, y una vision clara. Si quieren saber mas, aqui estan nuestros contactos.

**[TU]**

 Gracias.  Preguntas?

---