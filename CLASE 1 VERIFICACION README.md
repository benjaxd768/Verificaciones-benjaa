* Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 * Click nbfs://nbhost/SystemFileSystem/Templates/Classes/Main.java to edit this template
 */
package clase.pkg1.benja;

import javax.swing.JOptionPane;

/**
 *
 * @author Laboratorio
 */
public class Clase1Benja {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // TODO code application logic here
        //comentarios con //
//atajo control shift c para comment 

// vamos a iniciar con declaraciones tipo+identificador unico }
        String variable1;
//int variable1; esto es un error nunca se deben tener dos variables iguales 
        int variableUno; //toda variable inicia en minuscula
        String vAriable1;
        variable1 = "Esto es el valor que lleva este texto";
        double miData;

//miData = 0.0;
        JOptionPane.showMessageDialog(null, variable1);
        JOptionPane.showMessageDialog(null, "" + "");
        JOptionPane.showMessageDialog(null, "PRIMER TEXTO" + "SEGUNDO TEXTO");
        JOptionPane.showMessageDialog(null, "PRIMER TEXTO" + "\nSEGUNDO TEXTO");
        
        int edad=0;
        String edadString="18";
        edadString=JOptionPane.showInputDialog("DIGITA LA EDAD PARA TOMAR ALCOHOL", edad);
        edad = Integer.parseInt(edadString);
        edad +=3;
        edadString +=3;
        JOptionPane.showMessageDialog(null, edadString);
        JOptionPane.showMessageDialog(null, edad);


//JOptionPane.showMessageDialog(null, miData); ES TODA ERRROR PORQUE LA VARIABLE NO ESTA INICIALIZADA 
//CONTROL ESPACIO PARA MENU
    }
//if(1==1)[ esto genera un error porque esta fuera de las llaves  
}
