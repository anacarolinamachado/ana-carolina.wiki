using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Lista07
{
    class Program
    {
        static void Main(string[] args)
        {

            /*
             * Ler uma quantidade indeterminada de números, um de cada vez, conte
               quantos números foram fornecidos e quantos deles são positivos,
               mostrando estas informações.Termine a leitura se o usuário digitar zero(0).             
             */
             
            int num;
            int count = 0, countPos = 0;

            do
            {
                count++;
                Console.WriteLine(count+" - Digite um número: ");
                num = Convert.ToInt16(Console.ReadLine());

                if (num > 0)
                {
                    countPos++;
                }             

            } while (num != 0);


            Console.WriteLine("count: " + count);
            Console.WriteLine("countPos: " + countPos);


            Console.ReadKey();
             

        }
    }
}