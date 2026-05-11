
- If no access modifier is defined, the member is **private** by default.

- C# supports the following access modifiers: **public, private, protected, internal, protected internal.**

- the **public** access modifier makes the member accessible from the outside of the class. The **private** access modifier makes members accessible only from within the class and hides them from the outside.

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
namespace SoloLearn
{
    class BankAccount {
        private double balance=0;
        public void Deposit(double n) {
            balance += n;
        }
        public void Withdraw(double n) {
            balance -= n;
        }
        public double GetBalance() {
            return balance;
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            BankAccount b = new BankAccount();
            b.Deposit(199);
            b.Withdraw(42);
            Console.WriteLine(b.GetBalance());
        }
    }
}

We used encapsulation to hide the **balance** member from the outside code. Then we provided restricted access to it using public methods. The class data can be read through the **GetBalance** method and modified only through the **Deposit** and **Withdraw** methods.

You cannot directly change the **balance** variable. You can only view its value using the public method. This helps maintain data integrity.

We could add different verification and checking mechanisms to the methods to provide additional security and prevent errors.
