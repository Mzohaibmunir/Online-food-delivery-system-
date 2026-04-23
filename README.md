# Online-food-delivery-system-
Online Food Delivery System is a C++ console-based project using OOP and file handling. It allows customers to view menu, place orders, and generate bills. Admin can manage items, view orders, and track revenue. Data is stored in files for persistence. It demonstrates real-world system design and core programming concepts.
This is code 

#include<iostream>
#include<fstream>
using namespace std;

class User{
protected:
    string id,name,number,address;

public:
    User(){
        cout<<endl<<"[User Object Created]"<<endl;
    }

    void input(){
        cout<<"           USER DETAILS           "<<endl;

        cout<<"Enter ID: ";
        cin>>id;
        cout<<"Enter Name: ";
        cin>>name;
        cout<<"Enter Number: ";
        cin>>number;
        cout<<"Enter Address: ";
        cin>>address;
    }

    void output(){
        cout<<"            USER INFO             "<<endl;

        cout<<"ID      : "<<id<<endl;
        cout<<"Name    : "<<name<<endl;
        cout<<"Number  : "<<number<<endl;
        cout<<"Address : "<<address<<endl;
    }

    virtual void payment(){
        cout<<"Default Payment Method"<<endl;
    }

    ~User(){
        cout<<"[User Object Destroyed]"<<endl;
    }
};

class Products{
private:
    int id;
    string name;
    float price;

public:
    Products(){
        cout<<"[Product Object Created]"<<endl;
    }

    void input(){
        cout<<"           ADD PRODUCT            "<<endl;

        cout<<"Enter ID: ";
        cin>>id;
        cout<<"Enter Name: ";
        cin>>name;
        cout<<"Enter Price: ";
        cin>>price;
    }

    void output(){
        cout<<"ID    : "<<id<<endl;
        cout<<"Name  : "<<name<<endl;
        cout<<"Price : "<<price<<endl;
    }

    int getId(){ return id; }
    string getName(){ return name; }
    float getPrice(){ return price; }
};

class Admin:public User{
private:
    string username,password;

public:
    void getlogindata(){
//        cout<<"           ADMIN LOGIN            "<<endl;

        cout<<"Enter Username: ";
        cin>>username;
        cout<<"Enter Password: ";
        cin>>password;
    }

    void login(){

        if(username=="zohaib" && password=="123"){
            cout<<"Login Successful"<<endl;
        
        }
        else{
            cout<<"Invalid Username or Password"<<endl;
            exit(0);
        }
    }


    void addproducts(){
        Products p;
        p.input();

        ofstream file("productss.txt", ios::app);
        file<<p.getId()<<" "<<p.getName()<<" "<<p.getPrice()<<endl;
        file.close();

        cout<<"Product Added Successfully"<<endl;
    }

    void delproducts(){
        cout<<endl<<"       DELETE PRODUCT        "<<endl;

        string delname;
        cout<<"Enter Product Name: ";
        cin>>delname;

        ifstream file("productss.txt");
        ofstream temp("temp.txt");

        int id; string name; float price;
        bool found=false;

        while(file>>id>>name>>price){
            if(name==delname){
                found=true;
                continue;
            }
            temp<<id<<" "<<name<<" "<<price<<endl;
        }

        file.close();
        temp.close();

        remove("productss.txt");
        rename("temp.txt","productss.txt");

        if(found)
            cout<<"Product Deleted"<<endl;
        else
            cout<<"Product Not Found"<<endl;
    }

    void vieworder(){
	
        cout<<"           ORDER REPORT           "<<endl;

        ifstream file("order.txt");
        if(!file){
            cout<<"File not found"<<endl;
            return;
        }

        string item;
        int qty,total;
        int count=0, grandtotal=0;

        while(file>>item>>qty>>total){
            cout<<"Item     : "<<item<<endl;
            cout<<"Quantity : "<<qty<<endl;
            cout<<"Total    : "<<total<<endl;

            grandtotal+=total;
            count++;
        }

        cout<<"Total Orders  : "<<count<<endl;
        cout<<"Total Revenue : "<<grandtotal<<endl;

        file.close();
    }

    void logout(){
        cout<<"Logged Out Successfully"<<endl;
    }
};

class Customer:public User{
public:
    Customer(){
        cout<<"[Customer Object Created]"<<endl;
    }

    void showproducts(){
        cout<<"           PRODUCT LIST           "<<endl;

        ifstream file("productss.txt");

        int id; string name; float price;

        cout<<"ID    Name        Price"<<endl;

        while(file>>id>>name>>price){
            cout<<id<<"    "<<name<<"    "<<price<<endl;
        }

        file.close();
    }

    void order(){
        cout<<endl<<"        PLACE ORDER        "<<endl;

        int choice,qty;
        char more;

        int ids[20],qts[20],totals[20];
        string names[20];
        int count=0;

        do{
            cout<<"Enter Product ID: ";
            cin>>choice;
            cout<<"Enter Quantity: ";
            cin>>qty;

            ifstream file("productss.txt");

            int id; string name; float price;
            bool found=false;

            while(file>>id>>name>>price){
                if(id==choice){
                    found=true;

                    int total=price*qty;

                    ids[count]=id;
                    qts[count]=qty;
                    names[count]=name;
                    totals[count]=total;
                    count++;

                    cout<<"Added: "<<name<<endl;
                    break;
                }
            }

            if(!found){
                cout<<"Invalid Product ID"<<endl;
            }

            file.close();

            cout<<"Add more? (y/n): ";
            cin>>more;

        }while(more=='y');

        int grandtotal=0;

        cout<<endl<<"        ORDER SUMMARY         "<<endl;

        for(int i=0;i<count;i++){
            cout<<names[i]<<" x"<<qts[i]<<" = "<<totals[i]<<endl;
            grandtotal+=totals[i];
            saveorder(names[i],qts[i],totals[i]);
        }

        cout<<"Total Bill: "<<grandtotal<<endl;
    }

    void payment(){
        cout<<"             PAYMENT              "<<endl;

        int method;

        cout<<"1. Cash on Delivery"<<endl;
        cout<<"2. Card Payment"<<endl;
        cout<<"Enter Method: ";
        cin>>method;

        if(method==1)
            cout<<"Cash on Delivery Selected"<<endl;
        else if(method==2){
            string card;
            cout<<"Enter Card Number: ";
            cin>>card;
            cout<<"Payment Successful"<<endl;
        }
        else
            cout<<"Invalid Method"<<endl;
    }

    void saveorder(string name,int qty,int total){
        ofstream file("order.txt", ios::app);
        file<<name<<" "<<qty<<" "<<total<<endl;
        file.close();
    }

    ~Customer(){
        cout<<"[Customer Object Destroyed]"<<endl;
    }
};

int main(){
    cout<<"       FOOD DELIVERY SYSTEM       "<<endl;

    string choice;
    cout<<"Enter role (customer/admin): ";
    cin>>choice;

    if(choice=="customer"){
        Customer c;
           Admin a;
        a.getlogindata();
        a.login();
    

        c.showproducts();

        char again;
        do{
            c.order();
            cout<<"Order again? (y/n): ";
            cin>>again;
        }while(again=='y');

        c.input();

        User* u=&c;
        u->payment();

        cout<<"Order will be delivered in 25 minutes"<<endl;
    }

    else if(choice=="admin"){
        Admin a;
        a.getlogindata();
        a.login();

        int option;

        do{
            cout<<"           ADMIN PANEL            "<<endl;

            cout<<"1. Add Product"<<endl;
            cout<<"2. View Products"<<endl;
            cout<<"3. Delete Product"<<endl;
            cout<<"4. Order Report"<<endl;
            cout<<"5. Logout"<<endl;
            cout<<"Enter Option: ";
            cin>>option;

            if(option==1)
                a.addproducts();
            else if(option==2){
                Customer c;
                c.showproducts();
            }
            else if(option==3)
                a.delproducts();
            else if(option==4)
                a.vieworder();
            else if(option==5)
                a.logout();

        }while(option!=5);
    }

    return 0;
}