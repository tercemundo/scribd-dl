# Scribd Downloader

Herramienta para descargar documentos de Scribd como PDF o imágenes.

## Características

- Descarga documentos de Scribd en formato PDF
- Soporte para descarga de páginas como imágenes
- No requiere Selenium - implementación ligera con BeautifulSoup

## Requisitos

Python 3.8+ y las siguientes dependencias:

```
beautifulsoup4==4.14.3
bs4==0.0.2
Deprecated==1.3.1
img2pdf==0.6.3
lxml==6.1.0
packaging==26.2
pikepdf==10.5.1
pillow==12.2.0
soupsieve==2.8.3
typing_extensions==4.15.0
wrapt==2.1.2
```

## Instalación

1. Clonar el repositorio:
```bash
git clone https://github.com/tercemundo/scribd-dl.git
cd scribd-dl
```

2. Crear entorno virtual (opcional pero recomendado):
```bash
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# Windows: venv\Scripts\activate
```

3. Instalar dependencias:
```bash
pip install -r requirements.txt
```

## Uso

### Descargar como PDF:
```bash
python final-andando-12042026.py "URL_DEL_DOCUMENTO"
```

### Descargar como imágenes:
```bash
python final-andando-12042026.py "URL_DEL_DOCUMENTO" --images
```

Los archivos se guardan en:
- `scribd/images/` - imágenes (si se usa flag `--images`)
- `scribd/` - archivo PDF generado

## Estructura del Proyecto

```
scribd-downloader/
├── final-andando-12042026.py  # Script principal
├── requirements.txt           # Dependencias Python
├── .gitignore                  # Archivos ignorados por Git
└── README.md                   # Este archivo
```

## Notas

- Requiere conexión a internet para descargar contenido de Scribd
- El documento debe ser accesible públicamente
- Algunas funciones pueden requerir cuenta premium de Scribd según el tipo de contenido