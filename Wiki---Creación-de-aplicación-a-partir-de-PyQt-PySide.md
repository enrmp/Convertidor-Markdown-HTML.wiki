# Día 01
### Viernes 18/02/22
Para comenzar con la creación de la aplicación, he realizado un primer prototipo que no será el definitivo.

![](https://raw.githubusercontent.com/enrmp/Convertidor-Markdown-HTML/main/assets/prototipo_01.png)
***
Tras la creación de este primer borrador, llevé a cabo los prototipos definitivos, así cómo el flujo de la aplicación.

![](https://github.com/enrmp/Convertidor-Markdown-HTML/blob/main/assets/01.png?raw=true)
***
![](https://github.com/enrmp/Convertidor-Markdown-HTML/blob/main/assets/02.png?raw=true)
***
![](https://github.com/enrmp/Convertidor-Markdown-HTML/blob/main/assets/03.png?raw=true)
***
![](https://github.com/enrmp/Convertidor-Markdown-HTML/blob/main/assets/04.png?raw=true)
***
![](https://github.com/enrmp/Convertidor-Markdown-HTML/blob/main/assets/05.png?raw=true)
***
![](https://github.com/enrmp/Convertidor-Markdown-HTML/blob/main/assets/06.png?raw=true)
***
![](https://github.com/enrmp/Convertidor-Markdown-HTML/blob/main/assets/07.png?raw=true)

***

![](https://github.com/enrmp/Convertidor-Markdown-HTML/blob/main/assets/proceso.gif?raw=true)

# Día 02
### Jueves 24/02/22
Hoy he comenzado con la programación de la aplicación. He decidido usar la arquitectura Model/View, haciendo uso de controladores (en la carpeta `controllers`), y vistas (en la carpeta `views`).

He hecho uso de `Qt Designer` para la creación de la vista de la aplicación. Este programa, genera un archivo .ui que he convertido automaticamente a .py para generar la vista de la carpeta `views` y para poder unirlo al controlador.

Para realizar el controlador (parte lógica de la aplicación) he usado Visual Studio Code.

En el controlador he usado el paquete Markdown, para convertir el texto en Markdown a HTML. Referencia: [Markdown Repository](https://github.com/Python-Markdown/markdown)

# Día 03
### Viernes 25/02/22
Para añadirle funcionalidad extra en el menú de la aplicación, decidí realizar una función para exportar el Markdown escrito y otra para exportar el HTML generado. Funcionalidad creada a partir del módulo `QFileDialog`. Referencia: [QFileDialog](https://doc.qt.io/qtforpython/PySide6/QtWidgets/QFileDialog.html)

Ésta aplicación permite realizar acciones con comandos del teclado, que aparecen en el menú de la aplicación.

Por último he generado un icono para la aplicación y la he convertido de .py a .exe, siendo así un ejecutable. Lo he realizado con el paquete `PyInstaller` de Python.

# Observaciones
El diseño y desarrollo de esta aplicación se ha llevado a cabo en 9 horas y 32 minutos