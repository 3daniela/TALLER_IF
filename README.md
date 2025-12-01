
 class Main {
    public static void main(String[] args) {

        Scanner cine;
        cine = new Scanner(System.in);

        System.out.print("Ingresa tu edad: ");
        int edad = cine.nextInt();

        if (edad >= 13) {
            System.out.println("Puedes entrar a la película para mayores de 13.");
        } else {
            System.out.println("No puedes entrar, elige una película apta para tu edad.");
        }
    }
}







class par_o_impar {

    public static void main(String[] args) {
        Scanner p = new Scanner(System.in);
        System.out.print("ingrse el numero entero");
        int numero= p.nextInt();
        if (numero % 2 == 0) {
            System.out.println("Numero par");
        } else{
            System.out.println("El numero es impar");

        }






class saludo {
  
    public static void main(String[] args) {
        Scanner s = new Scanner(System.in);
        System.out.print("ingrse la hora");
        int numero= s.nextInt();

        if (numero >=6 && numero <=12 ) {
            System.out.println("buenos dias");
        }if (numero >=12 && numero <=18 ) {
            System.out.println("buenas tardes");
        }if  (numero >=18 && numero <=23 ) {
            System.out.println("buenas noches");
        }
    }
} 



class descuento {

    public static void main(String[] args) {
        Scanner d = new Scanner(System.in);

    }
}

//System.out.print("ingrse la hora");
//        int numero= s.nextInt();

//       if (numero >=6 && numero <=12 ) {
//         System.out.println("buenos dias");
//    }if (numero >=12 && numero <=18 ) {
//      System.out.println("buenas tardes");
//   }if  (numero >=18 && numero <=23 ) {    
//    System.out.println("buenas noches");
//   }



 class Envio Premium {
 
    public static void main(String[] args) {

        java.util.Scanner sc = new java.util.Scanner(System.in);

        boolean esPremium;
        double monto;

        System.out.print("¿Tienes membresía Premium? (true/false): ");
        esPremium = sc.nextBoolean();

        System.out.print("Monto de la compra: ");
        monto = sc.nextDouble();

        if (esPremium || monto >= 50) {
            System.out.println("Envío gratis.");
        } else {
            System.out.println("No aplica envío gratis.");
        }
    }
}
       




class Acceso {

    public static void main(String[] args) {

        java.util.Scanner sc = new java.util.Scanner(System.in);

        String claveCorrecta = "secreto123";
        String claveIngresada;

        System.out.print("Ingresa la contraseña: ");
        claveIngresada = sc.nextLine();

        // Comparación conceptual con ==
        if (claveIngresada == claveCorrecta) {
            System.out.println("Acceso concedido.");
        } else {
            System.out.println("Acceso denegado.");
        }
    }
}



    }

}


class LicenciaConducir {

    public static void main(String[] args) {

        java.util.Scanner sc = new java.util.Scanner(System.in);

        int edad;
        boolean aproboExamen;

        System.out.print("Edad: ");
        edad = sc.nextInt();

        System.out.print("¿Aprobó examen teórico? (true/false): ");
        aproboExamen = sc.nextBoolean();

        if (edad >= 16 && aproboExamen) {
            System.out.println("Licencia habilitada.");
        } else {
            System.out.println("No cumple los requisitos.");
        }
    }
}



class Temperatura {

    public static void main(String[] args) {

        java.util.Scanner sc = new java.util.Scanner(System.in);

        double temp;

        System.out.print("Temperatura en °C: ");
        temp = sc.nextDouble();

        if (temp < 10) {
            System.out.println("Frío");
        } else if (temp <= 25) {
            System.out.println("Agradable");
        } else {
            System.out.println("Caluroso");
        }
    }
}





class temperatura {

    public static void main(String[] args) {
        // esto es para leer lo que ponga el usuario
        java.util.Scanner lector = new java.util.Scanner(System.in);

        // aqui pido la temperatura
        System.out.println("Temperatura en °C:");
        double temp = lector.nextDouble();

        // ahora empiezan las condiciones
        if (temp < 10) {
            // si es menos de 10
            System.out.println("Frío");
        } else {
            // si no es menos de 10, veo si es 25 o menos
            if (temp <= 25) {
                // esta entre 10 y 25
                System.out.println("Agradable");
            } else {
                // si no es ninguna de las anteriores, es mas de 25
                System.out.println("Caluroso");
            }
        }

        // cierro el lector
      
    }
}





class Licencia {

    public static void main(String[] args) {
        // Declaro variables como en la imagen
        boolean tieneLicencia;
        boolean estaVigente;
        boolean cumpleCategoria;

        // Uso Scanner para leer
        java.util.Scanner input = new java.util.Scanner(System.in);

        // Pido los datos
        System.out.print("Ingrese tieneLicencia (si/no): ");
        tieneLicencia = input.nextBoolean();

        System.out.print("Ingrese estaVigente (si/no): ");
        estaVigente = input.nextBoolean();

        System.out.print("Ingrese cumpleCategoria (si/no): ");
        cumpleCategoria = input.nextBoolean();

        // Empieza la lógica del IF como en la imagen

        // SI NO tieneLicencia ENTONCES
        if (!tieneLicencia) {
            // ESCRIBIR "No puede aplicar"
            System.out.println("No puede aplicar");
        }
        // SINO SI NO estaVigente ENTONCES
        else if (!estaVigente) {
            // ESCRIBIR "No puede aplicar"
            System.out.println("No puede aplicar");
        }
        // SINO SI NO cumpleCategoria ENTONCES
        else if (!cumpleCategoria) {
            // ESCRIBIR "No puede aplicar"
            System.out.println("No puede aplicar");
        }
        // SINO
        else {
            // ESCRIBIR "Puede aplicar a la vacante"
            System.out.println("Puede aplicar a la vacante");
        }
        // FIN SI

       
    }
}





class Semaforo {

    public static void main(String[] args) {
        // INICIO

        // DEFINIR color COMO CADENA
        String color;
        java.util.Scanner scanner = new java.util.Scanner(System.in);

        // ESCRIBIR "Color del semáforo (rojo/amarillo/verde):"
        System.out.print("Color del semáforo (rojo/amarillo/verde): ");

        // LEER color
        color = scanner.nextLine();

        // SI color == "rojo" ENTONCES
        if (color.equals("rojo")) {
            // ESCRIBIR "Detente."
            System.out.println("Detente.");
        }
        // SINO SI color == "amarillo" ENTONCES
        else if (color.equals("amarillo")) {
            // ESCRIBIR "Precaución."
            System.out.println("Precaución.");
        }
        // SINO SI color == "verde" ENTONCES
        else if (color.equals("verde")) {
            // ESCRIBIR "Avanza."
            System.out.println("Avanza.");
        }
        // SINO
        else {
            // ESCRIBIR "Color no reconocido."
            System.out.println("Color no reconocido.");
        }
        // FIN SI
        // FIN
    }
}



class Evento {

    public static void main(String[] args) {

        java.util.Scanner sc = new java.util.Scanner(System.in);

        int edad;
        int cupos;

        System.out.print("Edad: ");
        edad = sc.nextInt();

        System.out.print("Cupos disponibles: ");
        cupos = sc.nextInt();

        if (edad > 18 && cupos > 0) {
            System.out.println("Registro exitoso.");
        } else {
            if (edad <= 18) {
                System.out.println("No puedes registrarte: debes ser mayor de 18.");
            } else {
                System.out.println("No hay cupos disponibles.");
            }
        }
    }
}



class Intentos {

    static void main(String[] args) {
        // simulamos que ya tiene algunos intentos fallidos
        int intentosFallidos = 0;  // puedes cambiar este valor para probar

        // usando Scanner para que el usuario ingrese el valor
        java.util.Scanner sc = new java.util.Scanner(System.in);
        System.out.print("Ingrese cantidad de intentos fallidos: ");
        intentosFallidos = sc.nextInt();

        System.out.println("\n--- VERIFICACIÓN ---");
        System.out.println("Intentos fallidos registrados: " + intentosFallidos);

        // la condición principal
        if (intentosFallidos >= 3) {
            System.out.println("Cuenta bloqueada");
        } else {
            System.out.println("Puedes volver a intentar");
        }
    }
}




class Clima {

    static void main(String[] args) {
        java.util.Scanner sc = new java.util.Scanner(System.in);

        System.out.print("Clima actual: ");
        String clima = sc.nextLine();

        if (clima.equalsIgnoreCase("lluvia")) {
            System.out.println("Recomendación: Paraguas");
        }
        else if (clima.equalsIgnoreCase("soleado")) {
            System.out.println("Recomendación: Bloqueador solar");
        }
        else if (clima.equalsIgnoreCase("nublado")) {
            System.out.println("Recomendación: Chaqueta ligera");
        }
        else {
            System.out.println("No tengo recomendación para ese clima");
        }
    }
}



class Validacion {

    public static void main(String[] args) {
        java.util.Scanner sc = new java.util.Scanner(System.in);

        System.out.print("Ingresa tu alias: ");
        String alias = sc.nextLine();

        // Verifico si empieza con @
        boolean empiezaConArroba = alias.startsWith("@");

        // Verifico longitud entre 4 y 15
        int longitud = alias.length();
        boolean longitudValida = (longitud >= 4 && longitud <= 15);

        // Tomo la decisión
        if (empiezaConArroba && longitudValida) {
            System.out.println("Aceptarlo");
        } else {
            System.out.println("Indicar el motivo:");

            if (!empiezaConArroba) {
                System.out.println("- No empieza con '@'");
            }
            if (!longitudValida) {
                if (longitud < 4) {
                    System.out.println("- Es muy corto (mínimo 4 caracteres)");
                } else {
                    System.out.println("- Es muy largo (máximo 15 caracteres)");
                }
            }
        }

  class Politica {
  
    static void main(String[] args) {
        java.util.Scanner sc = new java.util.Scanner(System.in);

        System.out.print("¿Traes mascota? (si/no): ");
        String traeMascota = sc.nextLine();

        if (traeMascota.equalsIgnoreCase("si")) {
            System.out.print("¿Qué tipo de mascota? (perro/otro): ");
            String tipoMascota = sc.nextLine();

            if (tipoMascota.equalsIgnoreCase("perro")) {
                System.out.println("Hay parque canino disponible");
            } else {
                System.out.println("Bienvenido (zona común)");
            }
        }
        else if (traeMascota.equalsIgnoreCase("no")) {
            System.out.println("Sin restricciones");
        }
        else {
            System.out.println("Respuesta no reconocida");
        }


    }
}




class Bateria {

    public static void main(String[] args) {

        java.util.Scanner sc = new java.util.Scanner(System.in);

        System.out.print("Ingrese porcentaje de batería (0-100): ");
        int porcentaje = sc.nextInt();

        if (porcentaje < 20) {
            System.out.println("Cargar");
        }
        else if (porcentaje <= 80) {  // ya sabemos que es >= 20
            System.out.println("Batería suficiente");
        }
        else { // porcentaje > 80
            System.out.println("Nivel alto");
        }
    }
}



class Prestamo {

    public static void main(String[] args) {
        java.util.Scanner sc = new java.util.Scanner(System.in);

        System.out.print("Ingrese monto de multa pendiente (0 si no tiene): ");
        double multaPendiente = sc.nextDouble();

        if (multaPendiente > 0) {
            System.out.println("Préstamo denegado");
        } else {
            System.out.println("Préstamo permitido por 7 días");
        }
    }
}


class Moderacion {

    public static void main(String[] args) {
        java.util.Scanner sc = new java.util.Scanner(System.in);

        System.out.print("Ingrese el mensaje: ");
        String mensaje = sc.nextLine();

        // Convierto a minúsculas para búsqueda sin case-sensitive
        if (mensaje.toLowerCase().contains("spoiler")) {
            System.out.println("Advertir al usuario");
        } else {
            System.out.println("Publicar normalmente");
        }
    }



    
  class Seguridad {
  
    public static void main(String[] args) {
        java.util.Scanner sc = new java.util.Scanner(System.in);

        System.out.print("¿Es de noche? (true/false): ");
        boolean esDeNoche = sc.nextBoolean();

        System.out.print("¿Puerta abierta? (true/false): ");
        boolean puertaAbierta = sc.nextBoolean();

        if (esDeNoche && puertaAbierta) {
            System.out.println("Asegura la puerta");
        } else {
            System.out.println("Todo en orden");
        }
    }
}

