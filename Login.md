

package project;

import java.awt.*;

import java.awt.event.ActionEvent;

import java.awt.event.ActionListener;

import javax.swing.event.*;

import javax.swing.*;

public class login implements ActionListener {

    JTextField t1;

    JButton b1;

    JFrame f;

    JPasswordField t2;

    JLabel l1, l2;

    login() {

        f = new JFrame("LogIn Form");

        f.setContentPane(new JLabel(new ImageIcon("E:\\12.jpg")));
        
        l1 = new JLabel("Enter Username : ");

        l1.setBounds(150, 120, 200, 200);

         l1.setForeground(Color.white);

        l1.setFont(new Font("Georgia", Font.ITALIC, 16));
        
        f.add(l1);

        t1 = new JTextField();

        t1.setBounds(300, 200, 200, 30);

        f.add(t1);
        
         
        l2 = new JLabel("Enter Password : ");

        l2.setBounds(150, 250, 200, 30);

         l2.setForeground(Color.white);

        l2.setFont(new Font("Georgia", Font.ITALIC, 16));

        
        f.add(l2);

        t2 = new JPasswordField(20);

        t2.setBounds(300, 250, 200, 30);

        f.add(t2);

        b1 = new JButton("Login");

      //  b1.setBackground(Color.blue);

        b1.setBounds(400, 300, 100, 30);

        f.add(b1);

        f.setSize(1000, 700);

        f.setVisible(true);

        f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
       
        t1.addActionListener(this);

        t2.addActionListener(this);

        b1.addActionListener(this);
    
    }
    public void actionPerformed(ActionEvent e) {

        String value1=t1.getText();

        String value2=t2.getText();

        if(value1.equals("username")&&value2.equals("12345") ){

            new main();
           
        f.dispose();

        }
    
    }
    public static void main(String[] args) {

        new login();

    }

}
