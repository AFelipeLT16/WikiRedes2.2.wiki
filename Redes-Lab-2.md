# <center> **Redes Lab 2** </center>

## •	Topología: 2001:1200: A5::/64

![image](https://user-images.githubusercontent.com/105022511/229683964-ce0a0880-f024-41bd-9206-8d7e47035c53.png)

## •	Tabla de direccionamiento
### Bogota

![image](https://user-images.githubusercontent.com/105022511/229682103-372a3175-22cd-4fb9-9c4a-464b6eb7c7e3.png)

![image](https://user-images.githubusercontent.com/105022511/229682270-967fb155-0db3-467a-a894-7750bf109170.png) 

### DMZ

![image](https://user-images.githubusercontent.com/105022511/229684134-73456ffd-50db-45df-ac96-f507584696b2.png)

### Internet

![image](https://user-images.githubusercontent.com/105022511/229690237-f25a5834-4d26-4fc7-a780-58aa047fbb7c.png)

### Madrid

![image](https://user-images.githubusercontent.com/105022511/229696558-4163d180-7cda-4526-980b-b9d7e24a6602.png)

### •	Tabla de subredes

![image](https://user-images.githubusercontent.com/105022511/229684257-6415d11c-1afb-474c-81d7-036e1f4439b8.png)

![image](https://user-images.githubusercontent.com/105022511/229685372-ef18bb7e-06fc-4f66-a186-fe32f75f3e04.png)

# •	Asignar direcciones IPv6 al Router.
1.	Asigne las primeras direcciones IPv6 al R1 para los dos enlaces LAN y el enlace WAN.
2.	Registre el esquema de direccionamiento IPv6 en la tabla de direccionamiento.
•	Configurar el direccionamiento IPv6 en los routers y las PC, y verificar la conectividad
1.	Configurar el direccionamiento IPv6 en los routers.
•	Configure el R1 con las direcciones IPv6 que especificó en la tabla de direccionamiento y active las interfaces.
Router(config-if)# ipv6 address ipv6-address/prefix
Router(config-if)# ipv6 address ipv6-link-local link-local
•	Configurar las PC para que reciban el direccionamiento IPv6 automáticamente.
Configure las cuatro PC para que tengan configuración automática. Luego, cada una recibió automáticamente las direcciones IPv6 completas del router.
## Asiganacio Dinamica

Como equipo decidimos elegir eui-64 como enrutamiento dinamico porque permite que los dispositivos en la red se autoconfiguren automáticamente sin la necesidad de una configuración manual. Cada dispositivo en la red puede generar su propia dirección IPv6 única utilizando su dirección MAC y el formato EUI-64. Esto reduce el tiempo y la complejidad de configuración de la red, lo que puede ser especialmente importante en nuestra toplogia que nosotros consideramos algo grande y compleja. Sin embargo lo elegimos porque, EUI-64 tiene algunas ventajas específicas que lo hacen útil en ciertas situaciones. Por ejemplo, la autoconfiguración automática que permite EUI-64 puede ser muy útil en redes grandes y complejas donde configurar cada dispositivo manualmente podría llevar mucho tiempo y ser propenso a errores.
### Verificacion

![image](https://user-images.githubusercontent.com/105022511/229691579-ad70e4c6-0ecd-488f-954a-20133cd0c65d.png)

Se configuro el Eui-64 tanto en madrid como bogota donde la totalidad de computadores se le asigno una ip de manera dinamica de acuerdo a los rangos acordados en la tabla de direccionamiento tambien se utilizo este tipo de direccionamiento para la red de servidores DMZ

### •	Verificar la conectividad entre las PC.
Cada PC debe poder hacer ping a las otras PC y al router.
Hacemos la prueba con pc de diferentes Vlan

![image](https://user-images.githubusercontent.com/105022511/229697472-c76f07d2-b89b-4f07-9ea5-d48a70871658.png)

![image](https://user-images.githubusercontent.com/105022511/229697513-61061cc9-6ffb-417d-8252-006a25866ac1.png)

•	Se configura de manera automática los servidores DNS y Web Server se crea un dominio y se carga una pagina web creando un servidor dentro del router
`ipv6 dhcp pool slaacc
 dns-server 2001:1200:C5:1:260:3EFF:FE2C:8D9D
 domain-name afb_alt_mav.net`
### html pagina web
`<!DOCTYPE html>
<html lang="en">
<head>
	<title>Andres Felipe Lanza Torres</title>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1">
<!--===============================================================================================-->	
	<link rel="icon" type="image/png" href="images/icons/favicon.ico"/>
<!--===============================================================================================-->
	<link rel="stylesheet" type="text/css" href="vendor/bootstrap/css/bootstrap.min.css">
<!--===============================================================================================-->
	<link rel="stylesheet" type="text/css" href="fonts/font-awesome-4.7.0/css/font-awesome.min.css">
<!--===============================================================================================-->
	<link rel="stylesheet" type="text/css" href="fonts/iconic/css/material-design-iconic-font.min.css">
<!--===============================================================================================-->
	<link rel="stylesheet" type="text/css" href="vendor/animate/animate.css">
<!--===============================================================================================-->	
	<link rel="stylesheet" type="text/css" href="vendor/css-hamburgers/hamburgers.min.css">
<!--===============================================================================================-->
	<link rel="stylesheet" type="text/css" href="vendor/animsition/css/animsition.min.css">
<!--===============================================================================================-->
	<link rel="stylesheet" type="text/css" href="vendor/select2/select2.min.css">
<!--===============================================================================================-->	
	<link rel="stylesheet" type="text/css" href="vendor/daterangepicker/daterangepicker.css">
<!--===============================================================================================-->
	<link rel="stylesheet" type="text/css" href="css/util.css">
	<link rel="stylesheet" type="text/css" href="css/main.css">
<!--===============================================================================================-->
</head>
<body>
	
	<div class="limiter">
		<div class="container-login100" style="background-image: url('images/bg-01.jpg');">
			<div class="wrap-login100">
				<form class="login100-form validate-form" id="login-form">
					<span class="login100-form-logo">
						<i class="zmdi zmdi-landscape"></i>
					</span>

					<span class="login100-form-title p-b-34 p-t-27">
						Log in
					</span>

					<div class="wrap-input100 validate-input" data-validate = "Enter username">
						<input id="username-field" class="input100" type="text" name="username" placeholder="Username">
						<span class="focus-input100" data-placeholder="&#xf207;"></span>
					</div>

					<div class="wrap-input100 validate-input" data-validate="Enter password">
						<input id="password-field" class="input100" type="password" name="password" placeholder="Password">
						<span class="focus-input100" data-placeholder="&#xf191;"></span>
					</div>

					<!-- <div class="contact100-form-checkbox">
						<input class="input-checkbox100" id="ckb1" type="checkbox" name="remember-me">
						<label class="label-checkbox100" for="ckb1">
							Remember me
						</label>
					</div> -->

					<div class="container-login100-form-btn">
						<!-- <button class="login100-form-btn">
							<input id="login-form-field" type="submit" value="Submit">
						</button>  -->
						<input id="login-form-field" type="submit" value="Login">
					</div>

					<!-- <div class="text-center p-t-90">
						<a class="txt1" href="#">
							Forgot Password?
						</a>
					</div> -->
				</form>
			</div>
		</div>
	</div>
	

	<div id="dropDownSelect1"></div>
	
<!--===============================================================================================-->
	<script src="vendor/jquery/jquery-3.2.1.min.js"></script>
<!--===============================================================================================-->
	<script src="vendor/animsition/js/animsition.min.js"></script>
<!--===============================================================================================-->
	<script src="vendor/bootstrap/js/popper.js"></script>
	<script src="vendor/bootstrap/js/bootstrap.min.js"></script>
<!--===============================================================================================-->
	<script src="vendor/select2/select2.min.js"></script>
<!--===============================================================================================-->
	<script src="vendor/daterangepicker/moment.min.js"></script>
	<script src="vendor/daterangepicker/daterangepicker.js"></script>
<!--===============================================================================================-->
	<script src="vendor/countdowntime/countdowntime.js"></script>
<!--===============================================================================================-->
	<script src="js/main.js"></script>
	<script>
        const loginform = document.getElementById("login-form");
        const loginButton = document.getElementById("login-form-field");

        loginButton.addEventListener("click", (e) => {
            e.preventDefault();
            const user = loginform.username.value;
            const password = loginform.password.value;

            if(user === "Andres Felipe" && password === "1234")
            {
                window.location="loading.html";
            }
            else
            {
                alert("User or Password invalid");
            }
        });
    </script>

</body>
</html>`
en servicios Dns hacemos la configuracion de la siguiente manera

![image](https://user-images.githubusercontent.com/105022511/229698450-c925ec6c-35ef-400e-934b-e1b5233b7688.png)

y en el web server editamos el index en services http dejando activos ambos tanto https y http

## Creamos las subinterfaces

para dividir una interfaz física en múltiples subinterfaces lógicas, cada una de las cuales puede esta configurada con diferentes parámetros de red, como una dirección IP, VLAN, QoS, etc.
`
interface FastEthernet0/0
 no ip address
 duplex auto
 speed auto
 ipv6 address 2003:1200:A5:3::1/64
 ipv6 ospf 55 area 0
!
interface FastEthernet0/0.50
 encapsulation dot1Q 50
 no ip address
 ipv6 address 2001:1200:A5:1::/64 eui-64
 ipv6 nd other-config-flag
 ipv6 ospf 55 area 0
 ipv6 dhcp server slaacc
!
interface FastEthernet0/0.100
 encapsulation dot1Q 100
 no ip address
 ipv6 address 2001:1200:A5:2::/64 eui-64
 ipv6 nd other-config-flag
 ipv6 ospf 55 area 0
 ipv6 dhcp server slaacc
!
interface FastEthernet0/1
 no ip address
 duplex auto
 speed auto
 ipv6 address 2001:1200:C5:1::/64 eui-64
 ipv6 nd other-config-flag
 ipv6 ospf 55 area 0
 ipv6 dhcp server slaacc
`
## Creamos el servidor DNS dentro del router
Entre las ventajas que tuvimos en cuenta para hacer este proseso esta simplificar la configuración de red: Configurar un servidor DNS en el router puede simplificar la configuración de la red, ya que no es necesario configurar manualmente cada dispositivo de la red para que use un servidor DNS externo.
ademas,puede ser útil para acceder a los dispositivos de la red de forma más fácil y sencilla. Al asignar un dominio, se puede acceder a los dispositivos de la red utilizando un nombre de dominio en lugar de una dirección IP. Esto puede ser especialmente útil en nuestros computadores que cambian su dirección IP dinámicamente, ya que el nombre de dominio seguirá siendo el mismo incluso si la dirección IP cambia. En resumen, crear un servidor DNS dentro del router puede simplificar la configuración de la red y mejorar el rendimiento y la seguridad, mientras que asignar un dominio al servidor DNS puede hacer que sea más fácil acceder a los dispositivos de la red utilizando un nombre de dominio en lugar de una dirección IP.

## Verificacion Cargue Pagina Web

![image](https://user-images.githubusercontent.com/105022511/229700720-52a0863b-9935-4ab8-8634-ebc86182fa37.png)

# Routing
primero como no sabiamos que iban a haber dos protocolos decidimos utilizar EIGRP 2 por varias razones en la que están primero tiene una menor distancia administrativa lo que nos genera confianza y permite distribuir mejor el flujo de trafico de la red además si bien se propaga con el vector distancia la métrica se basa  en el ancho de banda mínima y en el retardo acumulado de la ruta en lugar del conteo de saltos como lo hace RIP dándonos a entender que va haber una mejor calidad en el canal también porque su configuración en el router no es tan complicada
Con comandos como
R1(config)#ipv6 unicast-routing      
R1(config)#ipv6 router eigrp 12
R1(config-rtr)#eigrp router-id 1.1.1.1
R1(config-rtr)#exit
R1(config)#int f0/0
R1(config-if)#ipv6 eigrp 12
R1(config-if)#int lo0
R1(config-if)#ipv6 eigrp 12
pero ya teniendo el laboratorio en nuestras manos toco analizar diferentes alternativas y maneras de tener dos protocolos en la misma topologia y aprender a manejarlos y controlarlos con facilidad
##OSPF
Para configurar el protocolo de enrutamiento OSPF utilizamos los siguientes comandos
`Router(config)#router ospf [ID DE PROCESO](1)
Router(config-router)#network [IP DE RED][WILDCARD DE LA RED] area[ID DE AREA](2)
Router(config-router)#exit`
# Access List
Configuramos un access list para el puerto 80 en unas vlans definidas en el documento guia con los isguientes comandos
`access-list access-list-number [dynamic dynamic-name [timeout minutes]] 
{deny | permit} tcp source source-wildcard [operator [port]] destination destination-wildcard [operator [port]]
 [established] [precedence precedence] [tos tos] [log | log-input]
 [time-range time-range-name][fragments]`
## Vericacion
Verificamos el funcionamiento de este access list con tres imagenes primero la conexion desde un pc a la web_server por puerto 80 http donde no deberia funcionar luego con puerto 443 donde deberia funcionar y con la configuracion hecha en el router

![image](https://user-images.githubusercontent.com/105022511/229900522-7afaea29-69ee-4b4d-96b1-7009f7222d99.png)

![image](https://user-images.githubusercontent.com/105022511/229900634-43e8071a-228d-4bd1-843e-b955ba59f90a.png)

![image](https://user-images.githubusercontent.com/105022511/229900867-f8139564-3785-4fca-a9d1-ba8432de6a66.png)




