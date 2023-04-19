# Act 3.1 - Trayectorias de lazo abierto
Dana Marian Rivera Oropeza - A00830027 \
Daniela Berenice Hernández de Vicente - A01735346 \
Alejandro Armenta Arellano - A01734879 

Iniciamos limpiando la pantalla y los datos que pudieron haber sido guardados en ejecuciones de códigos anteriores
``` matlab
clear all
close all
clc
```

Definimos las variables principales del código donde definimos la duración de la simulación y el tiempo de muestreo que nos dará la cantidad total de muestras en el vector t que usamos para manipular el resto del código. (En la explicación vamos a usar los valores para el cuadrado)
En este caso consideramos un tiempo de 8 segundos con muestras cada .05, para darle tiempo a la simulación y la cantidad de muestras para que realice el recorrido esperado, en este caso debemos considerar 160 muestras (8/.05) que se dividen entre cada uno de los movimientos y así tener una simulación donde se forme el cuadrado, de otra manera nos resultaría en una figura completamente diferente, aunque manteniendo los cuatro lados, esto se podría ver como una figura incompleta ya que no cierra la figura.

``` matlab
tf=8;             
ts=.05;  
t=0:ts:tf;
N= length(t); 
```

Definimos los parámetros iniciales, la posición de la que parte y después igualamos las posiciones de control, que se refiere al punto de control en el carro, que sería su punto medio o de equilibrio.

``` matlab
hx= zeros (1, N+1);       
hy= zeros (1, N+1);       

hx(1)= x1(1);       
hy(1)= y1(1);   
```

Realizamos el vector de velocidades utilizando como referencia los parámetros que obtuvimos al darle valores al vector t, esto para formar la trayectoria de manera correcta, en este caso corresponde a 20 muestras por movimiento a excepción del último paso en el que se considera una muestra más por la integración que se realiza para obtener la velocidad.

``` matlab
v=[1*ones(1,20) 0*ones(1,20) 1*ones(1,20) 0*ones(1,20) 1*ones(1,20) 0*ones(1,20) 1*ones(1,20) 0*ones(1,21)];
w=[0*ones(1,20) pi/2*ones(1,20) 0*ones(1,20) pi/2*ones(1,20) 0*ones(1,20) pi/2*ones(1,20) 0*ones(1,20) pi/2*ones(1,21)];
```

Se inicia el ciclo de la simulación donde se calcula la velocidad y las nuevas posiciones a partir de la integración, de igual forma se van actualizando las posiciones de control para cada momento de la simulación, pues se itera con respecto a N, que es el número de muestras.

``` matlab 
for k=1:N 
    
    phi(k+1)=phi(k)+w(k)*ts; % Integral numérica (método de Euler)      

   
    xp1=v(k)*cos(phi(k)); 
    yp1=v(k)*sin(phi(k));
 
    x1(k+1)=x1(k)+ ts*xp1; 
    y1(k+1)=y1(k)+ ts*yp1; 


    hx(k+1)=x1(k+1); 
    hy(k+1)=y1(k+1);
end
```
Se genera el código para la simulación en la que se dan los parámetros del plano, así como las características del carrito que usamos para simular el movimiento y la línea que traza la trayectoria de movimiento que se va siguiendo durante la duración de la simulación.

``` matlab
scene=figure;  
set(scene,'Color','white'); 
set(gca,'FontWeight','bold') ;
sizeScreen=get(0,'ScreenSize'); 
set(scene,'position',sizeScreen); 
camlight('headlight'); 
axis equal; 
grid on; 
box on; 
xlabel('x(m)'); ylabel('y(m)'); zlabel('z(m)'); 

view([135 35]);
axis([-3 3 -3 3 0 2]); 

scale = 4;
MobileRobot;
H1=MobilePlot(x1(1),y1(1),phi(1),scale);hold on;

H2=plot3(hx(1),hy(1),0,'r','lineWidth',2);
```
Finalmente se inicia el ciclo de la simulación donde trazamos el movimiento del robot, reasignando los valores utilizados según va avanzando.

``` matlab
step=1; 

for k=1:step:N
    
    delete(H1);    
    delete(H2);

    H1=MobilePlot(x1(k),y1(k),phi(k),scale);
    H2=plot3(hx(1:k),hy(1:k),zeros(1,k),'r','lineWidth',2);
    
    pause(ts);
    
    
end
```

## Resultados

### Cuadrado
![image](https://user-images.githubusercontent.com/100874942/232963789-6de34cdf-76d4-4041-9b61-a247f850a04c.png)

### Ruta definida por puntos
![image](https://user-images.githubusercontent.com/100874942/232964097-8061ec35-c111-4a35-abcf-799ed0780a3b.png)


