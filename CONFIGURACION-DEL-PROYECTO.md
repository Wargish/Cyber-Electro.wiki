Como requisito se necesita tener la version de .Net SDK 8.0
# PASO Inicial : Clonar Repositorio
`git clone https://github.com/Wargish/Cyber-Electro.git`

# PASO 1 : Instalar librerias nuget y npm
`dotnet nuget add source https://api.nuget.org/v3/index.json -n nuget.org`
* Ejecuta el comando en la terminal para instalar las librerias nuget
* Librería PDF: npm install pdfkit

#Precaucion si llega a presentar error npm se debe instalar node.js
`https://nodejs.org/en`
 
# PASO 2 : Instalar Sweet Alert 
`npm install sweetalert2`
* Ejecuta el comando en la terminal para instalar las librerias de Sweet Alert
# PASO 3 : Configuracion de Firebase 

* Para configurar firebase tiene que derigirse a "Firebase.js" que se encuentra : /wwwrooot/js/firebase.js

![image](https://github.com/Wargish/Cyber-Electro/assets/101837509/091e9103-5084-41a4-883f-43c190f6a9f6)

* Luego en el archivo "**firebase.js**" tiene que cambiar los parametros a los de su firebase que los encontrara en la configuracion de su firebase. 

![image](https://github.com/Wargish/Cyber-Electro/assets/101837509/fa054d8f-1c73-4f14-b323-5f16d6e7d720)

# Levantar Proyecto
* Para levantar el proyecto se ejecuta el siguiente comando en la terminal y en la ruta del proyecto :

`dotnet run`


![image](https://github.com/Wargish/Cyber-Electro/assets/101837509/ca54298c-8224-4860-9511-9e658b6a9ed1)


