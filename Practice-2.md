## Practica 2

Abrimos Netbeans y vamos a crear un segundo proyecto en la siguiente dirección

![](https://snag.gy/GTcf9n.jpg)

Vamos a crear la clase Celular.java

```java

package mx.edu.uam.practica2.dispositivos;

/**
 *
 * @author sidlors
 */
 public class Celular{
    
    public String modelo;
    String marca;
    public double precio;
    String color;
    long numero;
    boolean estaLibre=true;

      //constructor
    public Celular() {
        
    }

    
    //Sobrecarga del constructor
    public Celular(String modelo, String marca, double precio, String color, long numero, boolean estaLibre) {
        this.modelo = modelo;
        this.marca = marca;
        this.precio = precio;
        this.color = color;
        this.numero = numero;
        this.estaLibre = estaLibre;
    }
    
  
     
     
    //public visible para todos
    //    (package frendly) visible solo para el mismo paquete
    //protected Visible para si mismo y sus hereditarios
    //private Visible solo para si mismo
    
    public void marcaNumero(long numero){
        if(estaLibre){
          System.out.println("Marcando a... " + numero);
          estaLibre=false;
        }else
            System.out.println("Alerta: Mi Linea esta Ocupada!!");  
    }
    
    public void colgar(){
         estaLibre=true;
         System.out.println("Linea Libre..");
    }
    
    public void recibirLlamada(){
        
        if (estaLibre) {
            System.out.println("Ring...Ring...Ring...");
            System.out.println("Conversando...");
            estaLibre=false;
        } else {
            System.out.println("Beeep....  Beeep....");
            System.out.println("Linea ocupada.. deje su mensaje");
        }
    }
    
    public void conetarseInternet(String url){
        if (estaLibre) {
            System.out.println("Chrome://"+url);
        } else {
            
            System.out.println("Linea ocupada.. no se puede usar internet");
        }
        
    }
    
}
```

Vamos a crear la clase Aplicativo.java

```java
package mx.edu.uam.practica2;
import mx.edu.uam.practica2.dispositivos.Celular;
/**
 *
 * @author sidlors
 */
public class Aplicativo {
    
    

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // TODO code application logic here
       Celular celularHuawei= new Celular();
       Celular celularIphone6s=new Celular("6s","iPhone", 19000.00, "Blanco", 5345345354L, false);
        //System.out.println("precio " + celularHuawei.precio);
        System.out.println("modelo " + celularIphone6s.modelo);
        
        celularIphone6s.marcaNumero(43324234L);
        celularIphone6s.colgar();
        celularIphone6s.recibirLlamada();
         celularIphone6s.marcaNumero(43324234L);
         celularIphone6s.colgar();
         celularIphone6s.marcaNumero(43324234L);
         //Lo nuevo es que no permita hacer conexion a internet
         //cuando la linea este ocupada y mostralo en modo debbuger
        celularIphone6s.conetarseInternet("http://facebook.com");
        
        ///Ahora con el Huawei
        celularHuawei.marcaNumero(43324234L);
        celularHuawei.colgar();
        celularHuawei.recibirLlamada();
        celularHuawei.marcaNumero(43324234L);
        celularHuawei.marcaNumero(43324234L);
        celularHuawei.conetarseInternet("http://twitter.com");    
        System.out.println(celularHuawei.modelo);
                
                
        
    }
    
}
```


Vamos a insertar un breakpoint en Aplicativo Linea 15

![](https://snag.gy/aozhqA.jpg)

Vamos a iniciar el debuggin

![](https://snag.gy/V3CWn9.jpg)

Con F8 Vamos avanzando y viendo la consola de salida para ver y entender los mensajes

![](https://snag.gy/hH2ezE.jpg)

Si quieres entrar a la llamada de un metodo de la clase Celular, da F7

![](https://snag.gy/tQxCr3.jpg)

Quedando la salida mas o menos asi

```
debug:
modelo 6s
Alerta: Mi Linea esta Ocupada!!
Linea Libre..
Ring...Ring...Ring...
Conversando...
Alerta: Mi Linea esta Ocupada!!
Linea Libre..
Marcando a... 43324234
Linea ocupada.. no se puede usar internet
Marcando a... 43324234
Linea Libre..
Ring...Ring...Ring...
Conversando...
Alerta: Mi Linea esta Ocupada!!
Alerta: Mi Linea esta Ocupada!!
Linea ocupada.. no se puede usar internet
null
```
 
