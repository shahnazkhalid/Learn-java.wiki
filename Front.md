package project;

import java.awt.*;

import java.awt.event.ActionEvent;

import java.awt.event.ActionListener;

import javax.swing.event.*;

import javax.swing.*;


public class front implements ActionListener {

    JButton b1,b2, b3, b4,b5;

    JFrame f;

    front() {

        f = new JFrame("College Management System");

        f.setContentPane(new JLabel(new ImageIcon("E:\\img2.jpg")));

        b1 = new JButton("Teacher");

        b1.setBackground(Color.white);

        b1.setBounds(60, 50, 100, 40);

        f.add(b1);
        
        b2 = new JButton("Student");

        b2.setBackground(Color.white);

        b2.setBounds(60, 120, 100, 40);

        f.add(b2);
        
        b3 = new JButton("Administration");

        b3.setBackground(Color.white);

        b3.setBounds(60, 190, 120, 40);

        f.add(b3);
        
        b4 = new JButton("Marks");

        b4.setBackground(Color.white);

        b4.setBounds(60, 260, 100, 40);

        f.add(b4);
        
        b5 = new JButton("Fee");

        b5.setBackground(Color.white);

        b5.setBounds(60, 330, 100, 40);
        f.add(b5);
      
        f.setSize(600, 600);

        f.setVisible(true);

        f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        f.setResizable(false);
    
    b1.addActionListener(this);

    b2.addActionListener(this);

    b3.addActionListener(this);

    b4.addActionListener(this);

    b5.addActionListener(this);
    } 

    public void actionPerformed(ActionEvent e)
    {
        //Do something!

        if(e.getSource()==b1){
            
             new teacher1();

              f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

               f.dispose();
        }
        
        if(e.getSource()==b2){

            new student();

             f.dispose();
        }
        
        if(e.getSource()==b3){

              new Admin();

               f.dispose();
        }
        
        if(e.getSource()==b4){

            new Marks1();

              f.dispose();
        }
        
        if(e.getSource()==b5){

          new Fee();

           f.dispose();
        

        }
       
    }
    public static void main(String[] args) {

       new front();
    }
}