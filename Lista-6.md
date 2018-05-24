using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace exe._01
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Digite 10 números inteiros:\n\n");
            int[] n = new int[10];
            int impar = 0;
            int par = 0;

            for (int i = 0; i <= 9; i++)
            {
                Console.WriteLine("Digite o número:");
                n[i] = Convert.ToInt32((Console.ReadLine()));
            }

            foreach (var x in n)
            {
                if(x % 2 == 0)
                {
                    par++;
                } else
                {
                    impar++;
                }
            }

            Console.WriteLine("\n\nNúmeros impar: {0}", impar);
            Console.WriteLine("Números par: {0}", par);

            Console.ReadKey();
        }
    }
}


using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace exe._02
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Série de Fibonacci");

            Console.WriteLine("\nDigite o n−ésimo termo que você quer ir:");
            int n = Convert.ToInt32(Console.ReadLine());
            int[] bob = new int[n];
            bob[0] = 1;
            int ant = 0;

            for (int i = 0; i <= (n - 1); i++)
            {
                if (i != (n - 1))
                {
                    bob[i + 1] = bob[i] + ant;
                }

                ant = bob[i];
            }

            Console.WriteLine("O n-ésimo termo é: {0}", bob[n - 1]);

            Console.ReadKey();
        }
    }
}


using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace exe._03
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Digite um número para fazer o fatorial:");
            int n = Convert.ToInt32(Console.ReadLine());
            int[] f = new int[n];
            int rf = 1;
            int v = 1;

            //Montando o Array
            for (int i = 0; i <= (n - 1); i++)
            {
                if (i == 0)
                {
                    f[i] = n;
                }
                else
                {
                    f[i] = n - v;
                    v++;
                }
            }

            //Fatorial
            foreach (var x in f)
            {
                    rf *= x;
            }

            Console.WriteLine("\nO resultado do fatorial é: {0}", rf);
            Console.ReadKey();
        }
    }
}

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace exe._04
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Montar a Tabuada de:");
            int t = Convert.ToInt32(Console.ReadLine());

            Console.WriteLine("Começa por:");
            int c = Convert.ToInt32(Console.ReadLine());

            Console.WriteLine("Termina em:");
            int f = Convert.ToInt32(Console.ReadLine());

            int r = 0;

            Console.WriteLine("\n\nVou fazer a Tabuada de {0} começando em {1} e terminando em {2}", t, c, f);

            for (int i = c; i <= f; i++)
            {
                r = t * i;
                Console.WriteLine("{0} X {1} = {2}", t, i, r);
            }

            Console.ReadKey();
        }
    }
}


using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace exe._05
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Digite quantos termos você quer:");
            int n = Convert.ToInt32(Console.ReadLine());
            int[] lista = new int[n];
            int c = 1;

            for (int i = 0; i <= n - 1; i++)
            {
                Console.WriteLine("Digite o {0}° número:", c);
                lista[i] = Convert.ToInt32(Console.ReadLine());
                if ()
                {

                }
            }

            foreach (var item in collection)
            {

            }
            Console.ReadKey();
        }
    }
}