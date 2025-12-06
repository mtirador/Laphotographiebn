# La Photographie

Proyecto Drupal 10 para sitio web de fotografía profesional.

## 🚀 Tecnologías

- **Drupal 10**
- **Tema custom**: La Photographie (Bootstrap-based)
- **Entorno**: DDEV
- **Gestor de dependencias**: Composer
- **Preprocesador CSS**: SASS/SCSS
- **Task runner**: Gulp

## 📋 Requisitos

- PHP 8.1+
- Composer
- DDEV (recomendado)
- Node.js & npm

## ⚙️ Instalación

### 1. Clonar el repositorio
```bash
git clone https://github.com/mtirador/Laphotographiebn.git
cd Laphotographiebn
```

### 2. Instalar dependencias de Composer
```bash
composer install
```

### 3. Instalar dependencias del tema (Node)
```bash
cd web/themes/custom/laphotographie
npm install
```

### 4. Configurar DDEV
```bash
ddev start
ddev import-db --file=backup.sql.gz  # Si tienes un backup
```

### 5. Compilar assets del tema
```bash
cd web/themes/custom/laphotographie
gulp styles  # Compila SCSS a CSS
```

## 🎨 Estructura del Tema
```
web/themes/custom/laphotographie/
├── css/              # CSS compilado
├── media/            # Logos e imágenes del tema
├── scss/             # Archivos SASS fuente
├── templates/        # Templates Twig
│   ├── block/
│   ├── layout/
│   └── navigation/
├── gulpfile.js       # Configuración de Gulp
├── package.json      # Dependencias Node
└── laphotographie.info.yml
```

## 🛠️ Desarrollo

### Compilar CSS
```bash
cd web/themes/custom/laphotographie
gulp styles
```

### Limpiar caché de Drupal
```bash
ddev drush cr
```

## 📝 Configuración

El sitio utiliza el sistema de gestión de configuración de Drupal. Las configuraciones se exportan en `config/sync/`.

### Exportar configuración
```bash
ddev drush cex -y
```

### Importar configuración
```bash
ddev drush cim -y
```

## 👤 Autor

**Marta Tirador**  
GitHub: [@mtirador](https://github.com/mtirador)

## 📄 Licencia

Proyecto privado - Todos los derechos reservados
