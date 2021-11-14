
## Welcome to the U.R.E,Universal Robotics Educacion project wiki!  

This is a robotics project focused on making a cheap, fully customizable mobile manipulator robot for educational purposes. 

***

Parts List: 

3 x Stepper motors nema17 
3 x Nema driver A4988
1 x ffpga alhambra II
1 x 12-24v power supply (it should work better with 36v power supply)

***

Design historic:

# The gripper

Pinza basada en paralelogramos

![v1](https://github.com/JhonDL/U.R.E/blob/main/bitacora/pinza-v1.png)
Diseño inicial, los dedos no eran paralelogramos y los engranajes solo encajan torciendolos ligeramente hacia un lado. 

![v2](https://github.com/JhonDL/U.R.E/blob/main/bitacora/pinza-v2.png)
Los dedos son paralelogramos y se ha reforzado algunas partes fragiles. 

#### PLanetary gear

Añadimos engranaje planetario entre el engranaje planetario y el servo, asi aprovechamos que el movimiento de la pinza es un recorrido pequeño y no es necesario que sea rapido pero si un poco mas fuerte. 

![](https://github.com/JhonDL/U.R.E/blob/main/bitacora/engranaje-planetario-1-1.png)
![](https://github.com/JhonDL/U.R.E/blob/main/bitacora/engranaje-planetario-1-2.png)
![](https://github.com/JhonDL/U.R.E/blob/main/bitacora/engranaje-planetario-1-3.png)
ratio 4:1 

La primera version cuesta demasiado girarla, agrandamos por 0.05 y 0.1 el engranaje del ring exterior. 


***

# The Arm 

Basado en un MeArm o brazo paletizador, utiliza los paralelogramos para mantener el peso de los nemas cerca de la base y mantener bajo el numero de articulaciones facilitando los calculos para el movimiento, los costes y reduciendo el peso general. 


 # Stepper coupler

![](https://github.com/JhonDL/U.R.E/blob/main/bitacora/Stepper-coupling.png)

El collar del eje del nema, entra a presion en la pieza. Asi evitamos que se salga o que resbale facilmente
