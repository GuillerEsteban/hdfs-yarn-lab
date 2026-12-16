# Laboratorio HDFS y YARN

Practica de Big Data Aplicado.

## Contenido
- docker-compose.yml: configuracion del entorno Docker.
- conf/: archivos de configuracion de Hadoop.
- .gitignore: archivos y carpetas excluidos del control de versiones.

## Objetivo
Desplegar y configurar un entorno de trabajo con HDFS y YARN mediante Docker.

## Fecha de entrega
Fecha de entrega: 16/12/2026
## Arrancar y parar el laboratorio

Para iniciar el clúster HDFS y YARN:

```bash
docker compose up -d
```

Para comprobar el estado de los contenedores:

```bash
docker compose ps
```

Para detener el clúster:

```bash
docker compose down
```

