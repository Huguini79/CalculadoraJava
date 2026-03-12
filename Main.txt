import java.awt.*;
import java.awt.event.*;
import javax.swing.*;

public class Main {

    // // Offset en el array
    // public static Integer Offset = 0;       // Lo inicializamos a 0 por si acaso el recolector de basura de Java no hubiera hecho bien su trabajo | Me preocupo de esto porque voy a acceder a un elemento específico del array y que no quiero que apunte a basura

    public static String modo_de_operacion;

    public static Double convertido1;
    public static Double convertido2;

    public static Integer ConteoClicksSuma = 0;
    public static Integer ConteoClicksResta = 0;
    public static Integer ConteoClicksMultiplicacion = 0;
    public static Integer ConteoClicksDivision = 0;

    public static Boolean primer_o_segundo_array = false;       // Si es false, es el primer array, si es true, es el segundo array

    public static void main(String[] args) {
        // Inicializar el constructor de la ventana
        JFrame ventana = new JFrame("Calculadora hecha en Java - Huguini79");

        // Crear label que describe el campo de texto
        JLabel label = new JLabel("Resultado Final: ");

        // Campo de texto donde se muestra el resultado
        JTextArea resultado_final = new JTextArea();
        resultado_final.setPreferredSize(new Dimension(100, 30));

        // Crear los JPanels para los botones y el resultado final junto al label
        JPanel panel1 = new JPanel();
        JPanel panel2 = new JPanel();
        JPanel panel3 = new JPanel();
        JPanel panel4 = new JPanel();

        // Crear botones de la calculadora
        
        // Botones numéricos
        JButton boton1 = new JButton("1");
        JButton boton2 = new JButton("2");
        JButton boton3 = new JButton("3");
        JButton boton4 = new JButton("4");
        JButton boton5 = new JButton("5");
        JButton boton6 = new JButton("6");
        JButton boton7 = new JButton("7");
        JButton boton8 = new JButton("8");
        JButton boton9 = new JButton("9");
        JButton boton0 = new JButton("0");

        // Botones de suma/resta/multiplicación/división e igual
        JButton botonsuma = new JButton("+");
        JButton botonresta = new JButton("-");
        JButton botonmultiplicacion = new JButton("*");
        JButton botondivision = new JButton("/");
        JButton botonigual = new JButton("=");

        // Opciones de la ventana
        ventana.requestFocusInWindow();
        ventana.setVisible(true);   // Mostrar la ventana
        ventana.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        ventana.setSize(660, 550);
        ventana.setBackground(Color.YELLOW);
        ventana.setLayout(new FlowLayout());

        // Opciones de los JPanels

        // JPanel 1
        panel1.setVisible(true);
        panel1.setSize(200, 200);
        panel1.setLayout(new BoxLayout(panel1, BoxLayout.Y_AXIS));
        panel1.add(boton1);
        panel1.add(boton3);
        panel1.add(boton5);
        panel1.add(boton7);
        panel1.add(boton9);

        // JPanel 2
        panel2.setVisible(true);
        panel2.setSize(200, 200);
        panel2.setLayout(new BoxLayout(panel2, BoxLayout.Y_AXIS));
        panel2.add(boton2);
        panel2.add(boton4);
        panel2.add(boton6);
        panel2.add(boton8);
        panel2.add(boton0);

        // JPanel 3
        panel3.setVisible(true);
        panel3.setSize(200, 200);
        panel3.setLayout(new BoxLayout(panel3, BoxLayout.Y_AXIS));
        panel3.add(label);
        panel3.add(resultado_final);

        // JPanel 4
        panel4.setVisible(true);
        panel4.setSize(200, 200);
        panel4.setLayout(new BoxLayout(panel4, BoxLayout.Y_AXIS));
        panel4.add(botonsuma);
        panel4.add(botonresta);
        panel4.add(botonmultiplicacion);
        panel4.add(botondivision);
        panel4.add(botonigual);

        // ActionListener de los botones

        // Botones numéricos
        boton1.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                resultado_final.append("1");
            }
        });

        boton2.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                resultado_final.append("2");
            }
        });

        boton3.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                resultado_final.append("3");
            }
        });

        boton4.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                resultado_final.append("4");
            }
        });

        boton5.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                resultado_final.append("5");
            }
        });

        boton6.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                resultado_final.append("6");
            }
        });

        boton7.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                resultado_final.append("7");
            }
        });

        boton8.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                resultado_final.append("8");
            }
        });

        boton9.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                resultado_final.append("9");
            }
        });

        boton0.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                resultado_final.append("0");
            }
        });

        // Botones de suma/resta/multiplicación/división

        botonsuma.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                // ConteoClicksSuma++;
                modo_de_operacion = "suma";
                String conseguido = resultado_final.getText();
                convertido1 = Double.valueOf(conseguido);
                
                resultado_final.setText("");

                // if (primer_o_segundo_array == false) {
                    // resultado_final.setText("");
                    // primer_o_segundo_array = true;
                    // resultado_final.setText("");


                // }
                
                // if (ConteoClicksSuma == 2) {
                //     convertido2 = Double.valueOf(conseguido);
                //     // Double suma = convertido1 + convertido2;
                //     // resultado_final.setText(suma.toString());
                //     primer_o_segundo_array = false;
                // }
                
                // primer_o_segundo_array = true;
                // if (primer_o_segundo_array == true) {    // Es el segundo array
                    // String contenido_del_textarea = resultado_final.getText();
                    // convertido2 = Double.valueOf(contenido_del_textarea);
                    // Double suma = convertido1 + convertido2;
                    // resultado_final.setText(suma.toString());
                    // primer_o_segundo_array = false;
                // }

            }
        });
        
         botonresta.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                modo_de_operacion = "resta";
                String conseguido = resultado_final.getText();
                convertido1 = Double.valueOf(conseguido);
                
                resultado_final.setText("");

            }
        });

        botonmultiplicacion.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                modo_de_operacion = "multiplicacion";
                String conseguido = resultado_final.getText();
                convertido1 = Double.valueOf(conseguido);

                resultado_final.setText("");

            }
        });

        botondivision.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                modo_de_operacion = "division";
                String conseguido = resultado_final.getText();
                convertido1 = Double.valueOf(conseguido);
                
                resultado_final.setText("");
            }
        });

        botonigual.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                if (modo_de_operacion.equals("suma")) {
                    String conseguido2 = resultado_final.getText();
                    Double convertido2 = Double.valueOf(conseguido2);
                    Double suma = convertido1 + convertido2;
                    resultado_final.setText(suma.toString());
                    // primer_o_segundo_array = false;
                
                } else if (modo_de_operacion.equals("resta")) {
                    String conseguido2 = resultado_final.getText();
                    Double convertido2 = Double.valueOf(conseguido2);
                    Double resta = convertido1 - convertido2;
                    resultado_final.setText(resta.toString());

                } else if (modo_de_operacion.equals("multiplicacion")) {
                    String conseguido2 = resultado_final.getText();
                    Double convertido2 = Double.valueOf(conseguido2);
                    Double multiplicacion = convertido1 * convertido2;
                    resultado_final.setText(multiplicacion.toString());

                } else if (modo_de_operacion.equals("division")) {
                    String conseguido2 = resultado_final.getText();
                    Double convertido2 = Double.valueOf(conseguido2);
                    Double division = convertido1 / convertido2;
                    resultado_final.setText(division.toString());
                }
            }
        });

        // Agregar componentes
 
        ventana.add(label);
        ventana.add(resultado_final);

        ventana.add(panel1);
        ventana.add(panel2);
        ventana.add(panel3);
        ventana.add(panel4);
    }
}