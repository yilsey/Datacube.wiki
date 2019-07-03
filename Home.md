
# 1.	Instalar  si no esta librería :
•	sudo apt-get  install aha

# 2.	Crear un archivo .sh con las instrucciones que se van a correr en la tarea:

•	Se creó el archivo script_procesos.sh
 

# 3.	Crear directorios scripts y monitoreo en /opt
sudo mkdir /opt/scripts /opt/monitoreo

# 4.	Modificar permisos 
sudo chmod 777 /opt/scripts /opt/monitoreo



# 5.	Se coloca el archivo en el directorio que se desee, en el caso de SMBYC quedo en el siguiente directorio: /opt/scripts
#  

# 6.	Se cambian los permisos del archivo:
•	chmod 777  /opt/scripts/script_procesos.sh

# 7.	Editar el archivo que ejecuta las tareas con el siguiente comando:
•	crontab -e

 

•	escribir i, para insertar
•	adicionar la siguiente línea que significa que corra a las12:16pm todos los días el script de script_procesos.sh:
	16 12 * * * /opt/SMBC/scripts/script_procesos.sh
•	## Se sale de edición dando clic en la tecla 
         ESC
•	## Se salvan los cambios y se sale con :
         wq
•	## Se comprueban los cambios con el comando:
	 crontab–l
 

Listo… esto es todo 
