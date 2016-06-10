Continuando con el codigo de la practica 4, vamos a conocer un par de conceptos muy importantes

* Pruebas unitarias
* Covertura de Codigo

1.- Para eso instala en tu netbeans el siguiente plugin

![](https://snag.gy/YFtGS0.jpg)


2.- Vamos a crear una pruena unitaria, da clic derecho sobre el folder de sources *test packages*

![](https://snag.gy/6TtoFq.jpg)

No saldra un wizard, le vamos a dar los siguientes parametros


![](https://snag.gy/9o21M3.jpg)

3.- Copia el siguiente codigo y termina de realizar los imports correspondientes

```java
public class AppMainTest {

    private Television tv;
    private ControlRemoto controlTV;
    private ElectroDomestico blueRay;
    private ControlRemoto controlBlue;
    private ControlRemoto[] controles;
    private Familiar papa;

    public AppMainTest() {
    }

    @BeforeClass
    public static void setUpClass() {
    }

    @AfterClass
    public static void tearDownClass() {
    }

    @Before
    public void setUp() {
        tv = new Television();
        controlTV = new ControlTV();
        blueRay = new BlueRay();
        controlBlue = new ControlBlueRay();
        papa = new Padre();
        controles=new ControlRemoto[2];
        controles[0]=controlTV;
        controles[1]= controlBlue ;

        

        papa.setControlesRemotos(controles);
        controlTV = papa.getControlesRemotos()[0];
        controlTV.apagar(tv);
        ((ControlTV) controlTV).cambiarCanal(tv, 25);
    }

    @Test
    public void testApp() {
        
        assertSame(25, tv.getCanalActual());
    }

}
```

4.- Da clic derecho sobre el proyecto y da en run with JaCaCover

![](https://snag.gy/aKx974.jpg)

Revisa nuevamente todas tus clases, aquellas partes en color rosa son por las que tu pruena unitaria _**no pasa**_

Las partes de color verde son por donde si pasa

![](https://snag.gy/y1ejHP.jpg)

### TU TAREA

**Legar a una covertura total de tu proyecto de un 70% minimo**

![](https://snag.gy/sv7A2h.jpg)

Buena suerte!!


