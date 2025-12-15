package tienda.de.ropa.pkg1;
import java.util.*;
public class TiendaDeRopa1 {
    public static void main(String[] args) {
    Scanner sc=new Scanner (System.in);
    int opc,g,h,p,j,c,cs,ch;
    double r,rg,rh,rp,rj,rc,rcs,rch, valor1,valor2, ganancia,perdida;
    do{
            System.out.println("1: ventas");
            System.out.println("2: inventario general");
            System.out.println("3: Conocer los precios de cada producto");
            System.out.println("4: Venta Mensual");
            System.out.println("Teclea el numero de la funcion que desas utilizar");
            opc= sc.nextInt(); 
    switch(opc){
        case 1 -> {
            System.out.println("Introduce cuantas gorras vendiste: ");
            g=sc.nextInt();
            System.out.println("Introduce cuantas hoodies vendiste: ");
            h=sc.nextInt();
            System.out.println("Introduce cuantas playeras vendiste: ");
            p=sc.nextInt();
            System.out.println("Introduce cuantas calcetas venditse: ");
            c=sc.nextInt();
            System.out.println("Introduce cuantoa jeans vendiste");
            j=sc.nextInt();
            System.out.println("introduce cuantas camisas vendiste");
            cs=sc.nextInt();
            System.out.println("Intoroduce cuantos chamarras vendiste");
            ch=sc.nextInt();
            rg=g*88;
            rh=h*480;
            rp=p*172;
            rj=j*389;
            rc=c*110;
            rcs=cs*215;
            rch=ch*569;
            r=rg+rh+rp+rj+rc+rcs+rch;
            System.out.println("vendiste un total de:$"+rg+" en gorras");
            System.out.println("vendiste un total de:$"+rh+" en hoodies");
            System.out.println("vendiste un total de:$"+rp+" en playeras");
            System.out.println("vendiste un total de:$"+rj+" en jeans");
            System.out.println("vendiste un total de:$"+rc+" en calcetas");
            System.out.println("vendiste un total de:$"+rcs+" en camisas");
            System.out.println("vendiste un total de:$"+rch+" en chamarras");
            System.out.println("Tu venta total fue de:$"+r);
            }
        case 2 -> {
            System.out.println("Introduce el total de gorras:");
            g=sc.nextInt();
            System.out.println("Introduce el total de hoodies:");
            h=sc.nextInt();
            System.out.println("Introduce el total de playeras:");
            p=sc.nextInt();
            System.out.println("Introduce el total de jeans:");
            j=sc.nextInt();
            System.out.println("Introduce el total de calcetas:");
            c=sc.nextInt();
            System.out.println("Introduce el total de camisas:");
            cs=sc.nextInt();
            System.out.println("Introduce el total de chamarras:");
            ch=sc.nextInt();
            System.out.println("Tienes:"+g+" gorras");
            System.out.println("Tienes:"+h+" hoodies");
            System.out.println("Tienes:"+p+" players");
            System.out.println("Tienes:"+j+" jeans");
            System.out.println("Tienes:"+c+" calcetas");
            System.out.println("Tienes:"+cs+" camisas");
            System.out.println("Tienes:"+ch+" chamarras");
            rg=g*88;
            rh=h*480;
            rp=p*172;
            rj=j*389;
            rc=c*110;
            rcs=cs*215;
            rch=ch*569;
            r=rg+rh+rp+rj+rc+rcs+rch;
            System.out.println("Tienes:$"+r+" total en inventario");
            }
        case 3 -> { 
          String[][] productosPrecios = {
                {"gorra", "$88"},
                {"hoodie", "$480"},
                {"playera", "$172"},
                {"jeans", "$389"},
                {"calcetas", "$110"},
                {"camisas", "$215"},
                {"chamarras", "$569"}
        };
        System.out.println("Lista de productos y precios:");
        for (String[] productoPrecio : productosPrecios) {
            System.out.println("["+productoPrecio[0] + "]: [" + productoPrecio[1]+"]");
        }
          
          
        }
        case 4 -> {
            System.out.println("ingresa tu venta de este mes");
            valor1=sc.nextDouble();
            System.out.println("ingresa tu venta del mes anterior al que se encuentra en el presente");
            valor2=sc.nextDouble();
            if(valor1>valor2){
              ganancia=valor1-valor2;
               System.out.println("tuviste ganancias de: $"+ganancia); }
            else if(valor1<valor2){
               perdida= valor2-valor1;
               System.out.println("tuviste una perdidad de: $"+perdida);}
            else if(valor1==valor2){
                System.out.println("No ha habido ganancia ni perdida, sigamos mejorando");
            }
            }   
    }
      }while(opc<=4);
    }
} 
