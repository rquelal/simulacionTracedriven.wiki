import java.io.BufferedReader;
import java.io.FileNotFoundException;
import java.io.FileReader;
import java.io.IOException;
import java.util.ArrayList;
class Lector  {
	
	public static void leeContenido(String archivo) throws FileNotFoundException, IOException {
		ArrayList<String> al = new ArrayList<String>();
		String cadena;
		FileReader f = new FileReader(archivo);
		BufferedReader b = new BufferedReader(f);
		while((cadena = b.readLine())!=null){
			if 	( 	((cadena.indexOf("}")) == -1) &&
				(	((cadena.indexOf("1;")) > -1) || ((cadena.indexOf("2;")) > -1) ||
					((cadena.indexOf("3;")) > -1) || ((cadena.indexOf("4;")) > -1) ||
					((cadena.indexOf("5;")) > -1) ) )  {
				if ((cadena.indexOf("1;")) > -1){
					al.add(cadena + " machine working");
				}
				if ((cadena.indexOf("2;")) > -1){
					al.add(cadena + " machine failure");
				}
				if ((cadena.indexOf("3;")) > -1){
					al.add(cadena + " starting repair");
				}
				if ((cadena.indexOf("4;")) > -1){
					al.add(cadena + " finishing repair");
				}
				if ((cadena.indexOf("5;")) > -1){
					al.add(cadena + " user check");
				}
					
			}
		}
		b.close();
		for(int x=0;x<al.size();x++) {
			 System.out.println(al.get(x));
		}
	}
}


import java.io.FileNotFoundException;
import java.io.IOException;


public class TraceDrivenSimulation {
	
	public Lector l = new Lector();
	public String[] Archivo;
	

	public void Reader() throws FileNotFoundException, IOException{
		Lector.leeContenido("/Users/RQuelal/Desktop/Tiempos.txt");
	}
	
	public void run() throws FileNotFoundException, IOException {
		Reader();

	}

	
}

import java.io.FileNotFoundException;
import java.io.IOException;


public class DiscreteEventSimulation {

	public static void main(String[] args) throws FileNotFoundException, IOException  {
		
		TraceDrivenSimulation TDS = new TraceDrivenSimulation();
		TDS.run();
	}

}

