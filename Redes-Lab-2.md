# <center> **Redes Lab 2** </center>

## •	Topología: 2001:1200: A5::/64

![image](https://user-images.githubusercontent.com/105022511/229683964-ce0a0880-f024-41bd-9206-8d7e47035c53.png)

## •	Tabla de direccionamiento

![image](https://user-images.githubusercontent.com/105022511/229682103-372a3175-22cd-4fb9-9c4a-464b6eb7c7e3.png)

![image](https://user-images.githubusercontent.com/105022511/229682270-967fb155-0db3-467a-a894-7750bf109170.png) 

![image](https://user-images.githubusercontent.com/105022511/229684134-73456ffd-50db-45df-ac96-f507584696b2.png)

### Internet

![image](https://user-images.githubusercontent.com/105022511/229690237-f25a5834-4d26-4fc7-a780-58aa047fbb7c.png)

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

Como equipo decidimos elegir eui-64 como enrutamiento dinamico porque permite que los dispositivos en la red se autoconfiguren automáticamente sin la necesidad de una configuración manual. Cada dispositivo en la red puede generar su propia dirección IPv6 única utilizando su dirección MAC y el formato EUI-64. Esto reduce el tiempo y la complejidad de configuración de la red, lo que puede ser especialmente importante en redes grandes y complejas. Sin embargo lo elegimos porque, EUI-64 tiene algunas ventajas específicas que lo hacen útil en ciertas situaciones. Por ejemplo, la autoconfiguración automática que permite EUI-64 puede ser muy útil en redes grandes y complejas donde configurar cada dispositivo manualmente podría llevar mucho tiempo y ser propenso a errores.
### Verificacion

![image](https://user-images.githubusercontent.com/105022511/229691579-ad70e4c6-0ecd-488f-954a-20133cd0c65d.png)

Se configuro el Eui-64 tanto en madrid como bogota donde la totalidad de computadores se le asigno una ip de manera dinamica de acuerdo a los rangos acordados en la tabla de direccionamiento




