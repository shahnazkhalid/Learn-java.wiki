/*
 * To change this template, choose Tools | Templates
 * and open the template in the editor.
 */
package project;

import java.awt.Color;

import java.awt.Font;

import java.awt.event.*;

import java.sql.*;

import javax.swing.*;


public class Fee extends JFrame implements ActionListener {
    
    private Integer rollno;
  
    private String name;
 
    private String sclass;
    
    private Integer fees;
    
  

    JLabel l, l1, l2, l3,l4;

    JTextField t, t1, t2, t3,t4;

    JButton b, b1, b2,b3,b4;
   
     public void theQuery(String query) {

        Connection con = null;

        Statement st = null;

        try {

            con = DriverManager.getConnection("jdbc:mysql://localhost:3306/college_manag", "root", "");

            st = con.createStatement();

            st.executeUpdate(query);

            JOptionPane.showMessageDialog(null, "Query Executed");

        } catch (SQLException ex) {

            JOptionPane.showMessageDialog(null, ex.getMessage());
        }
     }
    public static void main(String[] args) {

        Fee obj = new Fee();
    }

    public Fee() {
        l = new JLabel("Enter rollno");

       l.setForeground(Color.red);

            l.setFont(new Font("Serif", Font.BOLD,15));
            
        l1 = new JLabel("Enter Name:");

        l1.setForeground(Color.red);

            l1.setFont(new Font("Serif", Font.BOLD,15));
            
        l2 = new JLabel("Enter Class:");

        l2.setForeground(Color.red);

            l2.setFont(new Font("Serif", Font.BOLD,15));
            
        l3 = new JLabel("Enter Fee_amount:");

        l3.setForeground(Color.red);

            l3.setFont(new Font("Serif", Font.BOLD,15));
            
         setContentPane(new JLabel(new ImageIcon("E:\\1234.jpg")));

        t = new JTextField();

        t1 = new JTextField();

        t2 = new JTextField();

        t3 = new JTextField();

         t4 = new JTextField();
 
        b = new JButton("Insert");

        b.setForeground(Color.red);

            b.setFont(new Font("Serif", Font.BOLD,15));
            
        b1 = new JButton("Update");

        b1.setForeground(Color.red);

            b1.setFont(new Font("Serif", Font.BOLD,14));
            
        b2 = new JButton("Delete");

        b2.setForeground(Color.red);

            b2.setFont(new Font("Serif", Font.BOLD,15));
            
        b3 = new JButton("Exit");

        b3.setForeground(Color.red);

            b3.setFont(new Font("Serif", Font.BOLD,15));
            
        b4 = new JButton("Back");

        b4.setForeground(Color.red);

            b4.setFont(new Font("Serif", Font.BOLD,15));
 
        l.setBounds(20, 40, 100, 20);

        l1.setBounds(20, 80, 100, 20);

        l2.setBounds(20, 120, 100, 20);

        l3.setBounds(20,160,100,20);
        
        t.setBounds(150, 40, 170, 30);

        t1.setBounds(150, 80, 170, 30);

        t2.setBounds(150, 120, 170, 30);

        t3.setBounds(150, 160, 170, 30);
        
        b.setBounds(100, 240, 80, 50);

        b1.setBounds(200, 240, 80, 50);

        b2.setBounds(300, 240, 80, 50);

        b3.setBounds(400, 240, 80, 50);

         b4.setBounds(500, 240, 80, 50);

        add(l1);

        add(l2);

        add(l);

        add(l3);
        
        add(t);

        add(t1);

        add(t2);

        add(t3);
       
        add(b);

        add(b1);

        add(b2);

        add(b3);

        add(b4);

        setLayout(null);

        setVisible(true);

        setSize(650, 350);

        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        setResizable(false);

        setTitle("Student Fee Information");
         
        b.addActionListener(new ActionListener() {

            @Override

            public void actionPerformed(ActionEvent e) {

                try {

                    theQuery("insert into fee (rollno,name,class,fee_amount) values('" + (t.getText()) + "','" + (t1.getText()) + "','" + (t2.getText()) + "','" + (t3.getText())+"')");
                }

             catch (Exception ex) {

                }
            }
        }
        );

        b1.addActionListener(new ActionListener() {

            @Override

            public void actionPerformed(ActionEvent e) {

                try {
                    theQuery("update fee set name='" + (t1.getText()) + "',class='" + (t2.getText()) + "',fee_amount='" + (t3.getText())  + "' where rollno='" + (t.getText()) + "'");

                } catch (Exception ex) {

                }
            }
        }
        );

        b2.addActionListener(new ActionListener() {
            
            @Override
            public void actionPerformed(ActionEvent e) {
                
                try {

                    theQuery("delete from fee where rollno=" + t.getText());

                } catch (Exception ex) {
                }
                
            }
        }
        );
        
        
        b3.addActionListener(new ActionListener() {
            
            @Override
            public void actionPerformed(ActionEvent e) {

                if(e.getSource()==b3){

                   dispose();
                }
                
            }
        }

        );
    
     b4.addActionListener(new ActionListener() {
            
            @Override

            public void actionPerformed(ActionEvent e) {

                if(e.getSource()==b4){

                   new front();

                   dispose();
                }
                
            }   
        }
        );    
    }  
    
 public Integer getrollno() {

        return rollno;
    }

   public void setrollno(int rollno) {
        
          this.rollno = rollno;     
    }
    

    public String getname() {

        return name;
    }

    public void setname(String name) {
      
        this.name = name;
               
    }

    public String getsclass() {

        return sclass;
    }

    public void setsclass(String sclass) {
      
        this.sclass = sclass;
      
    }

    public Integer getfees() {
        
        return fees;
    }

    public void fees(int fees) {
        
        this.fees= fees;
             
    }


    @Override
    public void actionPerformed(ActionEvent e) {

        throw new UnsupportedOperationException("Not supported yet.");
    }

}
