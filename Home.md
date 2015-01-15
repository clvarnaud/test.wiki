using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.IO; // necessaire pour la manipulation de fichers

namespace Projet_V1
{
    class MainClass
    {

        public static int nbMots;
        public static bool erreur = false;
        public static string fichierPrinc = @"prenoms_bordeaux.txt";
        public static void Main(string[] args)
        {

            string[][] tab;
            nbMots = ouvrirFichier(fichierPrinc);
            tab = remplirTab(fichierPrinc);
            acceuil();
            option(tab);
        }



        public static int ouvrirFichier(string fichier)
        {
            int nbMots = 0;
            try
            {
                Console.WriteLine("\nOuverture du fichier : " + fichier);

                // Création d'une instance de StreamReader pour permettre la lecture de notre fichier 
                System.Text.Encoding encoding = System.Text.Encoding.GetEncoding("iso-8859-1");
                StreamReader monStreamReader = new StreamReader(fichier, encoding);


                Console.WriteLine("Lecture du fichier txt, veuillez patienter...");
                System.Threading.Thread.Sleep(1000);
                Console.Clear();

                string mot = monStreamReader.ReadLine();

                // Lecture de tous les mots du dictionnaire (un par lignes) 
                while (mot != null)
                {
                    nbMots++;
                    mot = monStreamReader.ReadLine();

                }


                // Fermeture du StreamReader (attention très important) 
                monStreamReader.Close();


            }
            catch (Exception ex)
            {
                // Code exécuté en cas d'exception 
                Console.Write("Une erreur est survenue au cours de la lecture :");
                Console.WriteLine(ex.Message);
                fichierPrinc = cheminFichier();
                nbMots = ouvrirFichier(fichierPrinc);

            }
            return nbMots;
        }

        public static string cheminFichier()
        {
            Console.WriteLine("\n");
            Console.WriteLine(@"Entrez le chemin du fichier (exemple : C:/Users/.../.../prenoms_bordeaux.txt):");
            string fichier = Console.ReadLine();
            return fichier;

        }

        /*==================================
         * public static string[][] remplirTab(string fichier)
         *     Rôle : 
         *      fichier : 
         *      Sortie : string[][] 
         ==============================*/

        public static string[][] remplirTab(string fichier)
        {

            string[][] tab = new string[nbMots][];

            System.Text.Encoding encoding = System.Text.Encoding.GetEncoding("iso-8859-1");
            StreamReader monStreamReader = new StreamReader(fichier, encoding);
            int compt = 0;
            string mot;

            mot = monStreamReader.ReadLine();
            //Remplit chaque tableau de chaque mots
            while (mot != null)
            {
                tab[compt] = new string[4];
                tab[compt] = mot.Split();

                compt++;
                mot = monStreamReader.ReadLine();
            }
            compt = 0;
            while (compt < nbMots)
            {
                tab[compt][1] = ConvertirChaineSansAccent(tab[compt][1]);
                compt++;
            }

            return tab;
        }

        public static void acceuil()
        {
            Console.WriteLine("Bienvenue dans le guide des prénoms de la ville de Bordeaux \n");
            Console.WriteLine("Veuillez choisir une option:");
            Console.WriteLine("Pour sélectionner une option taper le chiffre correspondant.");

        }

        public static void option(string[][] tab)
        {

            Console.WriteLine("\nOptions:\n");
            Console.WriteLine("[1] Le nombre de naissances et le rang sur 100 d'un prénom quelconque sur une année donnée\n");
            Console.WriteLine("[2] Le top 10 sur une période donnée\n");
            Console.WriteLine("[3] Le nombre de naissances et le rang d'un prénom quelconque sur une période donnée\n");
            Console.WriteLine("[4] La tendance d'un prénom quelconque sur les N dernières années\n");
            Console.WriteLine("[5] L'année où le nombre de naissance est le plus élevé pour un prénom donné\n");
            Console.WriteLine("[6] Quitter\n");
            choixOption(tab);
        }
        /* ==================================
         * public static void choixOption(string[][] tab)
         *         Rôle : Permet de lancer la fonctionnalité voulue par l'utilisateur
         *      Fichier : 
         *      
         ==============================*/
        public static void choixOption(string[][] tab)
        {

            int choix;

            choix = SaisieEntierMenu(tab);

            switch (choix)
            {
                case 1:
                    Console.Clear();
                    personneAnnee(tab);
                    break;

                case 2:
                    Console.Clear();

                    top10(tab);
                    break;

                case 3:
                    Console.Clear();
                    personnePeriode(tab);
                    break;

                case 4:
                    Console.Clear();
                    tendance(tab, nbMots);
                    break;
                case 5:
                    Console.Clear();
                    topPrenom(tab);
                    break;

                case 6:
                    Console.Clear();
                    Console.WriteLine("\nLe programme va se fermer, merci de votre utilisation \n");
                    System.Threading.Thread.Sleep(1500);
                    Environment.Exit(0); ;
                    break;

                default:
                    Console.Clear();
                    Console.WriteLine("\nVotre choix ne correspond à aucune option\n" +
                        "Vous allez être rediriger vers le menu \n");
                    System.Threading.Thread.Sleep(1500);
                    Console.Clear();
                    option(tab);
                    break;

            }

        }
        /* ==================================
         * public static void personneAnnee(string[][] tab)
         *         Rôle : Affiche le rang sur 100 et le nombre de naissance d’un prénom sur une année
         *      Fichier : 
         *      
         ==============================*/

        public static void personneAnnee(string[][] tab)
        {
            int i = 0;

            Console.WriteLine("Option n°1");
            Console.WriteLine("\nLe nombre de naissances et le rang sur 100 d'un prénom " +
                "quelconque sur une année donnée.\n");

            string nom = saisieNom(tab);

            string annee = saisieAnnee(tab);

            while ((tab[i][1] + tab[i][0] != nom + annee))
            {
                if (i == (tab.Length - 1))
                {
                    Console.WriteLine("{0} n'apparaît pas dans le Top 100 de {1}", nom, annee);
                    finOption(tab);
                }
                i++;
            }

            Console.WriteLine("\nNaissances: {0} \nRang : {1}/100", tab[i][2], tab[i][3]);
            finOption(tab);
        }

        /*==================================
         *         public static void top10(string[][] tab)
         *      Rôle : Affiche le Top 10 des prénoms sur une période
         *      Fichier : 
         *      
         ==============================*/
        public static void top10(string[][] tab)
        {
            int i = 0, compt = 0, compt2 = 0;

            Console.WriteLine("Option n°2");
            Console.WriteLine("\nLe top 10 sur une période donnée\n");
            Console.WriteLine("Entrez la période:");
            Console.WriteLine("Début de la période:");
            string annee1 = saisieAnnee(tab);

            Console.WriteLine("Fin de la période:");
            string annee2 = saisieAnneeBis(tab, annee1);

            int varannee1 = int.Parse(annee1);
            int varannee2 = int.Parse(annee2);
            int nbrcase = (100 * (varannee2 - varannee1 + 1));
            string[] nom = new string[nbrcase];
            int[] nombre = new int[nbrcase];

            while (tab[i][0] != annee2)
            {
                i++;
            }
            while (int.Parse(tab[i][0]) != (int.Parse(annee1)))
            {
                while (compt < nbrcase)
                {
                    if (tab[i][1] == nom[compt])
                    {
                        nombre[compt] += int.Parse(tab[i][2]);
                        break;
                    }
                    compt++;
                }
                if (tab[i][1] != nom[nbrcase - 1] && compt == (nbrcase))
                {
                    nom[compt2] = tab[i][1];
                    nombre[compt2] = int.Parse(tab[i][2]);
                    compt2++;

                }

                i++;
                compt = 0;
            }
            i = 0;
            int j = 0;
            string annee;
            int var;
            for (j = 0; j < nbrcase; j++)
            {
                for (i = 0; i < nbrcase - 1; i++)
                {
                    if (nombre[i] > nombre[i + 1])
                    {
                        annee = nom[i];
                        nom[i] = nom[i + 1];
                        nom[i + 1] = annee;
                        var = nombre[i];
                        nombre[i] = nombre[i + 1];
                        nombre[i + 1] = var;
                    }
                }

            }
            i = 0;
            Console.WriteLine("\nTop 10 des prénoms entre {0} et {1}", annee1, annee2);
            while (i < 10)
            {
                if (nom[nbrcase - 1 - i] != null)
                {
                    Console.WriteLine("[{0}] " + nom[nbrcase - 1 - i] + "   " + nombre[nbrcase - 1 - i], i + 1);
                }
                i++;
            }
            finOption(tab);
        }

        /*==================================
         *         public static void personnePeriode(string[][] tab)
         *      Rôle : Affiche le nombre de naissances et le rang d’un prénom sur une période
         *      Fichier : 
         *      
         ==============================*/
        public static void personnePeriode(string[][] tab)
        {
            int i = 0, compt = 0, compt2 = 0;

            Console.WriteLine("Option n°3");
            Console.WriteLine("\nLe nombre de naissances et le rang d'un prénom quelconque sur une période donnée\n");

            string nomentree = saisieNom(tab);

            Console.WriteLine("Entrez la période:");
            Console.WriteLine("Début de la période:");
            string annee1 = saisieAnnee(tab);

            Console.WriteLine("Fin de la période:");
            string annee2 = saisieAnneeBis(tab, annee1);


            int varannee1 = int.Parse(annee1);
            int varannee2 = int.Parse(annee2);
            int nbrcase = (100 * (varannee2 - varannee1 + 1));
            string[] nom = new string[nbrcase];
            int[] nombre = new int[nbrcase];
            while (tab[i][0] != annee2)
            {
                i++;
            }
            while (int.Parse(tab[i][0]) != (int.Parse(annee1)))
            {
                while (compt < nbrcase)
                {
                    if (tab[i][1] == nom[compt])
                    {
                        nombre[compt] += int.Parse(tab[i][2]);
                        break;
                    }
                    compt++;
                }
                if (tab[i][1] != nom[nbrcase - 1] && compt == (nbrcase))
                {
                    nom[compt2] = tab[i][1];
                    nombre[compt2] = int.Parse(tab[i][2]);
                    compt2++;

                }
                i++;
                compt = 0;
            }
            i = 0;
            int j = 0;
            string annee;
            int var;
            for (j = 0; j < nbrcase; j++)
            {
                for (i = 0; i < nbrcase - 1; i++)
                {
                    if (nombre[i] > nombre[i + 1])
                    {
                        annee = nom[i];
                        nom[i] = nom[i + 1];
                        nom[i + 1] = annee;
                        var = nombre[i];
                        nombre[i] = nombre[i + 1];
                        nombre[i + 1] = var;
                    }
                }
            }
            i = 0;
            while (nom[i] != nomentree)
            {
                i++;
            }
            int rang = nbrcase - i + 1;
            Console.WriteLine("\nPour le prénom {0} sur la période {1}-{2}:\n", nom[i], annee1, annee2);
            Console.WriteLine("Naissances: {0}", nombre[i]);
            Console.WriteLine("Rang : {0}/{1}", rang, nbrcase);

            finOption(tab);

        }

        /*==================================
         *         public static void tendance(string[][] tab, int nbrCase)
         *      Rôle : Affiche la tendance sur les N dernières années d’un prénom saisie au préalable
         *      Fichier : 
         *      
         ==============================*/
        public static void tendance(string[][] tab, int nbrCase)
        {
            int i = 1, j = 0, compt = 0;
            double m1 = 0, m2 = 0, ecartMoy, calc = 0;
            double ecartType;
            Console.WriteLine("Option n°4");
            Console.WriteLine("\nLa tendance d'un prénom quelconque sur les N dernières années.\n");
            string nom = saisieNom(tab);
            int periode = int.Parse(derniereAnnee(tab));

            double[] tabEcart = new double[(nbrCase / 100) - periode - 1];
            while (int.Parse(tab[i][0]) != (int.Parse(tab[1][0]) - periode))
            {
                if (tab[i][1] == nom)
                {
                    m1 += int.Parse(tab[i][2]);
                    compt++;

                }
                i++;

            }

            m1 = m1 / (periode);
            while (i != nbrCase)
            {
                if (tab[i][1] == nom)
                {

                    m2 += int.Parse(tab[i][2]);
                    tabEcart[j] = double.Parse(tab[i][2]);
                    j++;


                }
                i++;
                compt++;

            }

            j = 0;
            m2 = m2 / (compt / 100);
            while (j < tabEcart.Length)
            {
                calc += (tabEcart[j] - m2) * (tabEcart[j] - m2);

                j++;
            }
            ecartType = Math.Sqrt(calc / tabEcart.Length);
            ecartMoy = m1 - m2;

            if (ecartMoy <= -2 * ecartType)
            {
                Console.Write("Le prénom {0} sur les {1} dernières années est à  l'abandon", nom, periode);

            }
            else if (-2 * ecartType < ecartMoy && ecartMoy < -ecartType)
            {
                Console.Write("Le prénom {0} sur les {1} dernières années est désuet", nom, periode);

            }
            else if (-ecartType <= ecartMoy && ecartMoy <= ecartType)
            {
                Console.Write("Le prénom {0} sur les {1} dernières années se maintient", nom, periode);

            }
            else if (ecartType < ecartMoy && ecartMoy < 2 * ecartType)
            {
                Console.Write("Le prénom {0} sur les {1} dernières années est en vogue", nom, periode);

            }
            else if (2 * ecartType <= ecartMoy)
            {
                Console.Write("Le prénom {0} sur les {1} dernières années explose", nom, periode);

            }
            else
            {
                Console.WriteLine(" PROBLEME");
            }

            finOption(tab);
        }

        /*==================================
         *         public static void topPrenom(string [][] tab)
         *      Rôle : Affiche l'année où le nombre de naissance est le plus élevé pour un prénom donné
         *      Fichier : 
         *      
         ==============================*/


        public static void topPrenom(string[][] tab)
        {
            int i = 0, naissMax = 0, compt = 0;
            Console.WriteLine("Option n°5");
            Console.WriteLine("\nL'année où le nombre de naissance est le plus élevé pour un prénom donné\n");
            string nom = saisieNom(tab);
            while (i < nbMots)
            {
                if (nom == tab[i][1] && int.Parse(tab[i][2]) > naissMax)
                {
                    naissMax = int.Parse(tab[i][2]);
                    compt = i;
                }
                i++;
            }
            Console.WriteLine(@"L'année où il y a eu le plus de naissance de {0} est {1}, avec {2}, et était classé {3}/100 "
                                , nom, tab[compt][0], tab[compt][2], tab[compt][3]);
            finOption(tab);
        }

        /*==================================
         *         public static void finOption(string[][] tab)
         *      Rôle : Permet de rediriger l'utilisateur vers le menu ou de quitter le programme
         *      Fichier : 
         *      
         ==============================*/

        public static void finOption(string[][] tab)
        {
            string choixUser;
            Console.WriteLine("\nVoulez-vous revenir au menu?");
            choixUser = Console.ReadLine();
            choixUser = choixUser.ToUpper();
            switch (choixUser)
            {
                case "OUI":
                    Console.Clear();
                    option(tab);
                    break;

                case "NON":
                    Console.WriteLine("Le programme va se fermer, merci de votre utilisation");
                    System.Threading.Thread.Sleep(1500);
                    Environment.Exit(0);
                    break;

                default:
                    Console.WriteLine("\nVeuillez répondre par oui ou non. \n");
                    System.Threading.Thread.Sleep(1500);
                    finOption(tab);
                    break;

            }
        }

        public static string saisieNom(string[][] tab)
        {
            //Déclaration Variables
            string prenom = null;
            string[] listePrenom = new string[nbMots];
            int i;
            bool find = false;
            listePrenom = liste(tab);


            while (find == false)
            {

                Console.WriteLine("Entrez le prénom:");
                prenom = Console.ReadLine();
                prenom = ConvertirChaineSansAccent(prenom);
                prenom = prenom.ToUpper();
                i = 0;

                while (i < listePrenom.Length)
                {

                    if (prenom == listePrenom[i])
                    {
                        find = true;

                    }

                    i++;
                }
                if (find == false)
                {
                    Console.WriteLine("Le prénom que vous avez renseigné ne figure pas dans le guide des prénoms");
                    Console.WriteLine("Nous vous invitons à entrer un nouveau prénom.\n");

                }



            }

            return prenom;
        }



        public static string saisieAnnee(string[][] tab)
        {
            //Déclaration Variables

            bool anneeIsValid = false;
            string saisie = null;
            int anneeFinFichier;
            int anneeDebutFichier;


            //Calcul du début du fichier et de la fin
            anneeDebutFichier = int.Parse(tab[nbMots - 1][0]);
            anneeFinFichier = int.Parse(tab[1][0]);

            //Obligation à l'utilisateur d'entrer un entier 
            while (!anneeIsValid)
            {
                bool anneeInt = false;
                int annee = -1;
                while (!anneeInt)
                {
                    Console.WriteLine("Date:");
                    saisie = Console.ReadLine();
                    if (int.TryParse(saisie, out annee))
                        anneeInt = true;
                    else
                    {
                        anneeInt = false;
                        Console.WriteLine("Vous devez obligatoirement entrer un entier");
                    }
                }


                //Contrôle de l'année
                if (annee > anneeFinFichier || annee < anneeDebutFichier)
                {
                    anneeIsValid = false;
                    Console.WriteLine("L'année saisie doit être comprise entre {0} et {1}"
                                       , anneeDebutFichier, anneeFinFichier);
                }
                else
                {
                    anneeIsValid = true;
                }

            }
            return saisie;
        }

        public static string saisieAnneeBis(string[][] tab, string annee1)
        {
            //Déclaration Variables

            bool anneeIsValid = false;
            string saisie = null;
            int anneeFinFichier;
            int anneeDebutFichier;
            int anneeDebutPeriode;

            //Calcul du début du fichier et de la fin
            anneeDebutFichier = int.Parse(tab[nbMots - 1][0]);
            anneeFinFichier = int.Parse(tab[1][0]);
            anneeDebutPeriode = int.Parse(annee1);


            //Obligation à l'utilisateur d'entrer un entier 
            while (!anneeIsValid)
            {
                bool anneeInt = false;
                int annee = -1;
                while (!anneeInt)
                {
                    Console.WriteLine("Date:");
                    saisie = Console.ReadLine();
                    if (int.TryParse(saisie, out annee))
                        anneeInt = true;
                    else
                    {
                        anneeInt = false;
                        Console.WriteLine("Vous devez obligatoirement entrer un entier");
                    }
                }


                //Contrôle de l'année
                if (annee > anneeFinFichier || annee < anneeDebutFichier)
                {
                    anneeIsValid = false;
                    Console.WriteLine("L'année saisie doit être comprise entre {0} et {1}"
                                       , anneeDebutFichier, anneeFinFichier);
                }
                if (annee < anneeDebutPeriode)
                {
                    anneeIsValid = false;
                    Console.WriteLine("L'année saisie doit être supérieure à {0} ", annee1);
                }

                else
                {
                    anneeIsValid = true;
                }

            }
            return saisie;
        }






        public static string[] liste(string[][] tab)
        {
            int i = 2;
            int j;
            int k = 1;
            int find = 0;

            string[] prenom = new string[nbMots];
            string prenomStock;

            prenom[0] = tab[1][1];


            while (i < nbMots)
            {

                prenomStock = tab[i][1];
                j = 0;
                while (j <= k)
                {

                    if (prenomStock == prenom[j])
                    {
                        find = 1;

                    }
                    if (find == 0 && k == j)
                    {
                        prenom[k + 1] = prenomStock;
                        k++;


                    }

                    j++;
                }
                i++;
                find = 0;
            }


            return prenom;
        }


        public static string ConvertirChaineSansAccent(string texte)
        {
            if ((texte != null) && (texte != string.Empty))
            {
                char[] oldChar = { 'À', 'Á', ' ', 'Ã', 'Ä', 'Å', 'à', 'á', 'â', 'ã', 'ä', 'å', 'Ò',
                                 'Ó', 'Ô', 'Õ', 'Ö', 'Ø', 'ò', 'ó', 'ô', 'õ', 'ö', 'ø', 'È', 'É',
                                 'Ê', 'Ë', 'è', 'é', 'ê', 'ë', 'Ì', 'Í', 'Î', 'Ï', 'ì', 'í', 'î',
                                 'ï', 'Ù', 'Ú', 'Û', 'Ü', 'ù', 'ú', 'û', 'ü', 'ÿ','Ñ','ñ','Ç','ç'};
                char[] newChar = { 'A', 'A', 'A', 'A', 'A', 'A', 'a', 'a', 'a', 'a', 'a', 'a', 'O',
                                 'O', 'O', 'O', 'O', 'O', 'o', 'o', 'o', 'o', 'o', 'o', 'E', 'E',
                                 'E', 'E', 'e', 'e', 'e', 'e', 'I', 'I', 'I', 'I', 'i', 'i', 'i',
                                 'i', 'U', 'U', 'U', 'U', 'u', 'u', 'u', 'u', 'y','N','n','C','c'};
                int i = 0;
                foreach (char monc in oldChar)
                {
                    texte = texte.Replace(monc, newChar[i]);
                    i++;
                }
            }
            return texte;
        }

        public static int SaisieEntierMenu(string[][] tab)
        {

            bool choixIsValid = false;
            int choix = -1;
            while (!choixIsValid)
            {
                Console.WriteLine("Veuillez indiquer l'option choisie: \n");
                string saisie = Console.ReadLine();
                if (int.TryParse(saisie, out choix))
                    choixIsValid = true;
                else
                {
                    choixIsValid = false;
                    Console.WriteLine("Vous devez obligatoirement entrer un entier");
                }
            }


            return choix;
        }

        public static string derniereAnnee(string[][] tab)
        {
            //Déclaration Variables

            bool anneeIsValid = false;
            string saisie = null;
            int anneeFinFichier;
            int anneeDebutFichier;
            int limit;

            //Calcul du début du fichier et de la fin
            anneeDebutFichier = int.Parse(tab[nbMots - 1][0]);
            anneeFinFichier = int.Parse(tab[1][0]);
            limit = (anneeFinFichier - anneeDebutFichier + 1);

            //Obligation à l'utilisateur d'entrer un entier 
            while (!anneeIsValid)
            {
                bool anneeInt = false;
                int annee = -1;
                while (!anneeInt)
                {
                    Console.WriteLine("Sur combien d'années voulez-vous voir la tendance ?");
                    saisie = Console.ReadLine();
                    if (int.TryParse(saisie, out annee))
                        anneeInt = true;
                    else
                    {
                        anneeInt = false;
                        Console.WriteLine("Vous devez obligatoirement entrer un entier");
                    }
                }


                //Contrôle de l'année
                if (annee > limit || annee < 0)
                {
                    anneeIsValid = false;
                    Console.WriteLine("L'année saisie doit être comprise entre 0 et {0}", limit);
                }
                else
                {
                    anneeIsValid = true;
                }

            }
            return saisie;
        }

    }

}









