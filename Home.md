# Pasos para instalar MongoDB en Ubuntu

1. **Actualizar el índice de paquetes**:
   ```sh
   sudo apt update

2. **Instalar las dependencias necesarias:**:
   ```sh
   sudo apt install gnupg

3. **Agregar la clave GPG de MongoDB:**:
   ```sh
   wget -qO - https://www.mongodb.org/static/pgp/server-6.0.asc | sudo apt-key add -


4. **Crear el archivo de lista para MongoDB:**:
   ```sh
   echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu $(lsb_release -cs)/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list

5. **Actualizar nuevamente el índice de paquetes:**:
   ```sh
   sudo apt update


6. **Instalar los paquetes de MongoDB:**:
   ```sh
   sudo apt install -y mongodb-org


7. **Iniciar el servicio de MongoDB:**:
   ```sh
   sudo systemctl start mongod

8. **Habilitar el servicio de MongoDB para que inicie al arrancar el sistema:**:
   ```sh
   sudo systemctl enable mongod

8. **Verificar el estado del servicio de MongoDB:**:
   ```sh
   sudo systemctl status mongod

MongoDB. (n.d.). Install MongoDB Community Edition on Ubuntu. Recuperado de https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/