
1.- Vamos a crear la practica 4 con la siguiente estructura

C:\Users\invitado\git\PracticasOCA\Practica4\\<\<**githubUser**\>\>\JavaApp4

2.- Luego copiamos la carpeta src de la practica 3 y la sobre escribimos en

_**C:\Users\invitado\git\PracticasOCA\Practica3\sidlors\JavaApp\src**_

a

_**C:\Users\invitado\git\PracticasOCA\Practica4\sidlors\JavaApp4**_

![](https://snag.gy/be8GBr.jpg)

3.- Vamos a renombrar los paquetes, haciendo clic derecho sobre ellos y refactor rename

![](https://snag.gy/v0sEte.jpg)


4.- Lo que sigue es que vamos a **"factorizar"** los atributos de cada paquete y vamos a crear un paquete adicional que modele los miembros de una familia


Son 3 clases abstractas en total

###ElectroDomestico

```java
public abstract class ElectroDomestico {
    
    private ControlRemoto control;
    private boolean estaEncendido;
    private String marca;

    
    public ControlRemoto getControl() {
        return control;
    }

    public void setControl(ControlRemoto control) {
        this.control = control;
    }

    public boolean isEstaEncendido() {
        return estaEncendido;
    }

    public void setEstaEncendido(boolean estaEncendido) {
        this.estaEncendido = estaEncendido;
    }

    public String getMarca() {
        return marca;
    }

    public void setMarca(String marca) {
        this.marca = marca;
    }

    
   

   
    
    
}

```

###Control Remoto

```java
public abstract  class ControlRemoto {
    
    private int numBaterias;
    private String tipoPila;


    /**
     * Enciende Aparatos
     * @param aparato 
     */
    public void encender(ElectroDomestico aparato) {
        
    }

    /**
     * Apaga Aparatos
     * @param aparato 
     */
    public void apagar(ElectroDomestico aparato) {
     
    }
    

    public int getNumBaterias() {
        return numBaterias;
    }

    public void setNumBaterias(int numBaterias) {
        this.numBaterias = numBaterias;
    }

    public String getTipoPila() {
        return tipoPila;
    }

    public void setTipoPila(String tipoPila) {
        this.tipoPila = tipoPila;
    }

    @Override
    public String toString() {
        return "ControlRemoto " + "numBaterias=" + numBaterias + ", tipoPila=" + tipoPila;
    }


}

```

###Familiar

```java
public abstract class Familiar {
    
    private String nombre;
    private int edad;
    private ControlRemoto[] controlesRemotos;

    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public int getEdad() {
        return edad;
    }

    public void setEdad(int edad) {
        this.edad = edad;
    }

    public ControlRemoto[] getControlesRemotos() {
        return controlesRemotos;
    }

    public void setControlesRemotos(ControlRemoto[] controlesRemotos) {
        this.controlesRemotos = controlesRemotos;
    }
    
    
    
}

```

5.- Haz que el resto de las clases concreta extienda (extends) de la clase Abstracta correspondiente.

ejemplo

###Padre extends Familiar

```java
public class Padre extends Familiar{
    
}
```

_____________
###ControlTV extends ControlRemoto

```java
public class ControlTV extends ControlRemoto {

    /**
     * Enciende Television
     * @param tv 
     */
    public void encender(Television tv) {
        super.encender(tv);
        System.out.println("Television Encendida");
    }

    /**
     * Apaga Television
     * @param tv 
     */
    public void apagar(Television tv) {
        super.apagar(tv);
        System.out.println("Television apagada");
    }

    /**
     * Sube volumen en al electrodomestico
     * @param aparato
     * @throws SistemaAparatosException 
     */
    public void subirVolumen(Television aparato) throws SistemaAparatosException  {
       
            Television tv = (Television) aparato;
            subeVolumenTV(tv);
      

    }

    /**
     * metodo privado que implementa la funcionalidad de subir volumen a TV
     * @param tv
     * @throws SistemaAparatosException 
     */
    private void subeVolumenTV(Television tv) throws SistemaAparatosException {
        if (tv.getVolumenActual() < tv.getVolumenMaximo()) {

        } else {
            throw new SistemaAparatosException("Este aparato ya tiene 'Volumen maximo'");
        }
    }
    
    /**
     * Cambia Siguiente canal en el televisor
     * @param tv 
     */
    public void cambiarCanalSiguiente(Television tv){
        tv.setCanalActual(tv.getCanalActual()+1);
    }

    /**
     *  Cambia al canal Anterior en el televisor
     * @param tv 
     */
    public void cambiarCanalAnterior(Television tv){
        tv.setCanalActual(tv.getCanalActual()+1);
    }
    
    /**
     *  Cambia canal dado por parametro 'canal' en el televisor
     * @param tv
     * @param canal 
     */
    public void cambiarCanal(Television tv, int canal){
        tv.setCanalActual(canal);
    }
}
```
____________
###Television extends ElectroDomestico

```java
public class Television extends ElectroDomestico{
    
    private int volumenMaximo;
    private int volumenActual;
    private int canalActual;

    public int getCanalActual() {
        return canalActual;
    }

    public void setCanalActual(int canalActual) {
        this.canalActual = canalActual;
    }
    
    

    public int getVolumenActual() {
        return volumenActual;
    }

    public void setVolumenActual(int volumenActual) {
        this.volumenActual = volumenActual;
    }
    
    public int getVolumenMaximo() {
        return volumenMaximo;
    }

    public void setVolumenMaximo(int volumenMaximo) {
        this.volumenMaximo = volumenMaximo;
    }
    
    

    
}
```

###AppMain

```java
public class AppMain {
 public static void main(String[] args) {
        
        // TODO code application logic here
          Television tv = new Television();

          ControlRemoto controlTV = new ControlTV();
          
          ElectroDomestico blueRay = new BlueRay();
          ControlRemoto controlBlue = new ControlBlueRay();
          
         ControlRemoto[] controles ={controlTV,controlBlue};
         
         Familiar papa = new Padre();
         
         papa.setControlesRemotos(controles);
         controlTV=papa.getControlesRemotos()[0];
         controlTV.apagar(tv);
         ((ControlTV)controlTV).cambiarCanal(tv, 25);
         System.out.println(tv.getCanalActual());
    }
}
```


6.- Termina de probar todas las clases restantes