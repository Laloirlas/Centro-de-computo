# LabCómputo — Control de Centro de Cómputo Universitario

Aplicación web desarrollada en **PHP + Laravel** con base de datos **MySQL** para el control en tiempo real de 10 estaciones de cómputo (`PC-01` a `PC-10`), validación anti-empalmes, gestión de roles (`admin` y `user`), papelera con borrado lógico y exportación de reportes.

## Requisitos del Entorno
- **Sistema Operativo:** Ubuntu 24.04 LTS (o entorno Linux/LAMP equivalente)
- **Servidor Web:** Apache 2.4 (`mod_rewrite` habilitado)
- **PHP:** 8.3 / 8.4 con extensiones `mysql`, `mbstring`, `xml`, `curl`, `zip`
- **Gestor de Dependencias:** Composer 2.x
- **Base de Datos:** MySQL Server (`control_ciber`)

## Instalación y Despliegue Rápido

1. **Clonar el repositorio o descomprimir `ciber-universitario.zip` e instalar dependencias:**
   ```bash
   git clone [https://github.com/Laloirlas/Centro-de-computo.git](https://github.com/Laloirlas/Centro-de-computo.git)
   cd ciber-universitario
   composer install --no-interaction --prefer-dist
