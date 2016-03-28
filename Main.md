package project;

import java.awt.*;

import java.awt.event.ActionEvent;

import java.awt.event.ActionListener;

import javax.swing.event.*;

import javax.swing.*;

public class main implements ActionListener {

    JButton b1;

    JFrame f;

    main() {

        f = new JFrame("College Management System");

        f.setContentPane(new JLabel(new ImageIcon("E:\\abc.png")));

        f.setSize(700, 600);

        f.setVisible(true);

        f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        f.setResizable(false);

        b1 = new JButton("Click here to continue>>");

        b1.setBackground(Color.green);

        b1.setBounds(500, 50, 200, 30);

        f.add(b1);

    b1.addActionListener(this);
    
    }

    public void actionPerformed(ActionEvent e)

    {
        //Do something!

       new front();

       f.dispose();
   

    }
        
    public static void main(String[] args) {

        main p = new main();
    }
}
            