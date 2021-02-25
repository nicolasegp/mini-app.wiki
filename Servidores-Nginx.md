En caso de estar usando servidores con Nginx, puede modificar la regla `try_files` para habilitar la opción de mod_rewrite. Esta opción nos permite cambiar nuestra url de `proyecto.com/index.php/seccion` a `proyecto.com/seccion` ayudando a mejorar la navegación y el SEO.

## Modificando try_files

en su archivo de configuración de Nginx debe modificar la linea de try_files que se encuentra dentro del contexto `location` de la siguiente manera:

```nginx
server {
	...
	location / {
		try_files $uri $uri/ /index.php?$args;
	}
	...
}
```

## try_files y subdominios

En caso de tener nuestro mini proyecto en un subdominio debemos cambiar un poco el archivo Por ejemplo, si estamos en el subdominio `/api` debemos colocar lo siguiente:

```nginx
server {
	...
	location /api/ {
		try_files $uri $uri/ /api/index.php?$args;
	}
	...
}
```