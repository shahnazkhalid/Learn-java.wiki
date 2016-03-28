package project;

import java.awt.Color;

import java.awt.Font;

import java.awt.event.*;

import java.sql.*;

import javax.swing.*;


public class Admin extends JFrame implements ActionListener{
   
    
    private Integer id;
  
    private String name;
 
    private String Address;
    
    private Integer Phoneno;
    
  

    JLabel l, l1, l2, l3,l4;

    JTextField t, t1, t2, t3,t4;

    JButton b, b1, b2,b3,b4;

    private String address;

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

        teacher1 obj = new teacher1();
    }

    public Admin() {

        l = new JLabel("Enter ID");

        l.setForeground(Color.red);

            l.setFont(new Font("Serif", Font.BOLD,15));
            
        l1 = new JLabel("Enter Name:");

        l1.setForeground(Color.red);

            l1.setFont(new Font("Serif", Font.BOLD,15));
            
        l2 = new JLabel("Enter Address:");

        l2.setForeground(Color.red);

            l2.setFont(new Font("Serif", Font.BOLD,15));
            
        l3 = new JLabel("Enter PhoneNo:");

        l3.setForeground(Color.red);

            l3.setFont(new Font("Serif", Font.BOLD,15));

            
         setContentPane(new JLabel(new ImageIcon("E:\\adm.jpg")));

        t = new JTextField();

        t1 = new JTextField();

        t2 = new JTextField();

        t3 = new JTextField();
 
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

        setTitle("Admin Information");
     
         
        b.addActionListener(new ActionListener() {

            @Override

            public void actionPerformed(ActionEvent e) {

                try {

                    theQuery("insert into clerk (id,name,address,phoneno) values('" + (t.getText()) + "','" + (t1.getText()) + "','" + (t2.getText()) + "','" + (t3.getText())+"')");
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

               theQuery("update clerk set name='" + (t1.getText()) + "',address='" + (t2.getText()) + "',phoneno='" + (t3.getText()) +  "' where id='" + (t.getText()) + "'");

                } catch (Exception ex) {

                }


            }
        }

        );

        b2.addActionListener(new ActionListener() {
            
            @Override

            public void actionPerformed(ActionEvent e) {

                
                try {

                    theQuery("delete from clerk where id=" + t.getText());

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

    public Integer getid() {

        return id;
    }

   public void setid(int id) {
        
          this.id = id;      
    }
    

    public String getname() {

        return name;
    }

    public void setname(String name) {
      
        this.name = name;
    }

  public String getAddress() {

        return Address;
    }

    public void setAddress(String address) {
      
        this.Address = address;
      
    }

    public Integer getPhoneno() {
        
        return Phoneno;
    }

    public void Phoneno(int Phoneno) {
        
        this.Phoneno= Phoneno;
            
    }
 
    @Override
    public void actionPerformed(ActionEvent e) {

     throw new UnsupportedOperationException("Not supported yet.");

    }

}
