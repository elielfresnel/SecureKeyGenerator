# **SecureKeyGen - Générateur Avancé de Clés Cryptographiques**

## **Résumé**
*SecureKeyGen* est un outil robuste de *génération de clés cryptographiques* conçu pour renforcer la *sécurité des données* grâce à l'utilisation de multiples *algorithmes de hachage*, *techniques de dérivation de clés*, *opérations XOR* et *méthodes de chiffrement symétrique*. Développé en *Java*, ce projet garantit une *génération de clés sécurisée et imprévisible* à des fins de chiffrement.  
L'outil respecte les normes cryptographiques modernes en intégrant *AES, 3DES, Blowfish, PBKDF2, SHA-1, SHA-256, SHA-512 et MD5*, afin d’offrir une *sécurité multicouche*.

## **Installation**
Clonez le dépôt puis accédez au dossier du projet :

```bash
git clone https://github.com/elielfresnel/SecureKeyGenerator.git
cd SecureKeyGen
```

## **Fonctionnalités Clés**
1. *Génération de clé en plusieurs étapes* – Génération de clés à l’aide de *PBKDF2*, d’opérations *XOR* et de *couches de chiffrement multiples*.
2. *Algorithmes de hachage* – Prend en charge *MD5, SHA-1, SHA-256 et SHA-512*.
3. *Fonction de dérivation de clé* – Implémente *PBKDF2* pour un renforcement de la sécurité.
4. *Chiffrement symétrique* – Utilise *AES, 3DES et Blowfish* pour sécuriser les clés.
5. *Mélange de clés basé sur XOR* – Ajoute de l’aléatoire et de la complexité à la génération.
6. *Chiffrement et déchiffrement de bout en bout* – Chiffre et déchiffre les données à l’aide de la clé générée.

## **Technologies Utilisées**
- **Langage :** Java  
- **Normes cryptographiques :**
  - *PBKDF2* – NIST SP 800-132  
  - *SHA-1* – ISO/IEC 10118-3, NIST FIPS 180-4 (*Obsolète*)  
  - *SHA-256, SHA-512* – ISO/IEC 10118-3, NIST FIPS 180-4  
  - *MD5* – ISO/IEC 10118-3 (*Obsolète*)  
  - *AES (Advanced Encryption Standard)* – ISO/IEC 18033-3, NIST FIPS 197  
  - *3DES (Triple DES)* – ISO/IEC 18033-3, NIST SP 800-67 (*Obsolète*)  
  - *Blowfish* – Utilisé largement mais sans standard officiel NIST

## **Méthodologie**
1. *Saisie utilisateur* – Accepte les données et la clé via l'entrée utilisateur.
2. *Hachage* – Génère quatre hachages différents (*MD5, SHA-1, SHA-256, SHA-512*).
3. *Dérivation et mélange de clés* :
   - Extraction de sous-chaînes à partir des hachages.
   - Dérivation de clés sécurisées avec *PBKDF2*.
   - Mélange via des opérations *XOR* pour augmenter l'entropie.
4. *Chiffrement multicouche* :
   - La clé générée est chiffrée successivement avec *AES, 3DES* et *Blowfish*.
5. *Génération finale de la clé* – Combinaison des résultats pour produire une *clé cryptographique sécurisée*.
6. *Chiffrement / Déchiffrement* – Utilisation de la clé générée pour chiffrer et déchiffrer les données utilisateur.

## **Conformité aux Normes de Sécurité**
*SecureKeyGen* respecte les meilleures pratiques cryptographiques modernes :

| Algorithme | Norme | État de sécurité |
|------------|--------|------------------|
| *MD5* | ISO/IEC 10118-3 | Faible (collisions connues) |
| *SHA-1* | ISO/IEC 10118-3, NIST FIPS 180-4 | Faible (attaques par collision possibles) |
| *SHA-256* | ISO/IEC 10118-3, NIST FIPS 180-4 | Fort |
| *SHA-512* | ISO/IEC 10118-3, NIST FIPS 180-4 | Fort |
| *PBKDF2* | NIST SP 800-132 | Sûr |
| *AES* | ISO/IEC 18033-3, NIST FIPS 197 | Sûr |
| *3DES* | ISO/IEC 18033-3, NIST SP 800-67 | Faible (*obsolète*) |
| *Blowfish* | Pas de standard officiel NIST | Assez sûr mais ancien |

## **Exemple d’Utilisation**
```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        System.out.print("Entrer les données : ");
        String data = scanner.nextLine();
        
        System.out.print("Entrer la clé : ");
        String key = scanner.nextLine();
        
        String generatedKey = SecureKeyGen.genKey(key);
        String cipherText = Symmetric_AES.encrypt_AES(data, generatedKey);
        String plainText = Symmetric_AES.decrypt_AES(cipherText, generatedKey);
        
        System.out.println("Original : " + data);
        System.out.println("Chiffré : " + cipherText);
        System.out.println("Déchiffré : " + plainText);
        
        scanner.close();
    }
}
```

## **Résultats**
- *Génération de clé robuste* utilisant des techniques cryptographiques avancées.
- *Sécurité multicouche* grâce à *PBKDF2*, *XOR* et plusieurs algorithmes de chiffrement.
- *Chiffrement AES* garantissant une *confidentialité élevée des données*.
- *Déchiffrement réussi* confirmant l’*intégrité et la sécurité des données*.

## **Conclusion**
*SecureKeyGen* est un système de génération de clés cryptographiques *avancé, sécurisé et efficace*. En combinant hachage, *PBKDF2*, opérations *XOR* et techniques de chiffrement multiples, il garantit une *génération de clés hautement imprévisible*, renforçant ainsi la sécurité globale des systèmes.  
Le projet respecte les directives cryptographiques de l’*ISO*, du *NIST* et des *standards industriels*, en faisant un outil fiable pour les professionnels de la sécurité et les développeurs.