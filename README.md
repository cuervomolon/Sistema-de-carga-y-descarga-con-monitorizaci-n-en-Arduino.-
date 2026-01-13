# Sistema-de-carga-y-descarga-con-monitoreo-en-Arduino.-
Este proyecto implementa un sistema basico de carga y descarga de un elemento de almacenamiento con monitoreo con Arduino.  
Se mide la energía almacenada en un capacitor mediante medicion de voltaje y corriente del mismo.

La simulación se realizo en proteus con el objetivo de validar la logica de control y los calculos de medicion. Sin embargo debido a limitaciones del simulador con sistemas de almacenamiento energetico, el comportamiento dinamico del voltaje no es siempre representativo del sistema real.

<img width="411" height="273" alt="image" src="https://github.com/user-attachments/assets/600b8f35-8459-4c5b-8bbe-b4fd5ec0d23f" />

# Limitaciones
El sistema  no mide la energia entregada durante la descarga en esta version. Asi mismo el sistema presenta comportamientos no ideales debido a las limitaciones de proteus al modelar almacenamiento energetico
