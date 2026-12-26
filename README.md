# gift in the bag at start (vMaNGOS pet collector)
Place l'item "Bon-cadeau" du collector vanilla dans le sac de chaque nouveau personnage 

> ⚠️‼️ Testé uniquement sous serveur local vMaNGOS: 
>
> vMaNGOS: Core revision: 6ac8a74 / 2026-12-17 05:25:03 +0200 / Win64 (little-endian) [world-daemon] 
>
> MariaDB: MariaDB 13.1.2-MariaDB source revision 8d58226507635114bf4547ce4e10a61f3e578c00 

###	_Dans mangosd.conf ajouter:_
```
###################################################################
# Custom settings
###################################################################
# 	Custom.CollectorsEdition
#		Autorise le contenu en jeu des éditions collectors.
#       Default: 1 - on
#                0 - off (= no Collector's items allowed ingame)
#		Current: 1
###################################################################
Custom.CollectorsEdition = 1
```

### _Puis exécuter ce bloc dans la base de données *mangos* via HeidiSQL:_
```
INSERT IGNORE INTO `playercreateinfo_item` (`race`, `class`, `itemid`, `amount`) VALUES
-- Humain (1) : Guerrier(1), Paladin(2), Voleur(4), Prêtre(5), Mage(8), Démoniste(9)
(1,1,14646,1),(1,2,14646,1),(1,4,14646,1),(1,5,14646,1),(1,8,14646,1),(1,9,14646,1),
-- Nain (3) : Guerrier(1), Paladin(2), Chasseur(3), Voleur(4), Prêtre(5)
(3,1,14647,1),(3,2,14647,1),(3,3,14647,1),(3,4,14647,1),(3,5,14647,1),
-- Gnome (7) : Guerrier(1), Voleur(4), Mage(8), Démoniste(9)
(7,1,14647,1),(7,4,14647,1),(7,8,14647,1),(7,9,14647,1),
-- Elfe de la Nuit (4) : Guerrier(1), Chasseur(3), Voleur(4), Prêtre(5), Druide(11)
(4,1,14648,1),(4,3,14648,1),(4,4,14648,1),(4,5,14648,1),(4,11,14648,1),
-- Orc (2) : Guerrier(1), Chasseur(3), Voleur(4), Chaman(7), Démoniste(9)
(2,1,14649,1),(2,3,14649,1),(2,4,14649,1),(2,7,14649,1),(2,9,14649,1),
-- Troll (8) : Guerrier(1), Chasseur(3), Voleur(4), Prêtre(5), Chaman(7), Mage(8)
(8,1,14649,1),(8,3,14649,1),(8,4,14649,1),(8,5,14649,1),(8,7,14649,1),(8,8,14649,1),
-- Tauren (6) : Guerrier(1), Chasseur(3), Chaman(7), Druide(11)
(6,1,14650,1),(6,3,14650,1),(6,7,14650,1),(6,11,14650,1),
-- Mort-vivant (5) : Guerrier(1), Voleur(4), Prêtre(5), Mage(8), Démoniste(9)
(5,1,14651,1),(5,4,14651,1),(5,5,14651,1),(5,8,14651,1),(5,9,14651,1);
```
### Usage: 
1. - créez un nouveau personnage comme d'habitude
2. - vérifiez le cadeau dans le sac dès le spawn 
3. - ...
4. - Profit
# 
# _infos:_

```
ID Race		ID Class 
1 Humain	1 War (Wawa) 
2 Orc   	2 Palouf   
3 Nain  	3 Chassou   
4 EdN   	4 Rogue 
5 UD   		5 Priest   
6 Tauren        7 Shamy
7 Gnome   	8 Mago    
8 Troll   	9 Warlock  
	        11 Drood
```
 
### _Cet item lance la quête associée selon la race du personnage:_
> Pour activer directement en jeu (GM) **.additem 14646**
```
14646	Bon-cadeau (Northshire) 		~ Northshire Gift Voucher	   (Humain)
14647 	Bon-cadeau (Vallée des Frigères) 	~ Coldridge Valley Gift Voucher	   (Nain/Gnome)
14648 	Bon-cadeau (Sombrevallon) 		~ Shadowglen Gift Voucher	   (Elfe)
14649 	Bon-cadeau (Vallée des épreuves) 	~ Valley of Trials Gift Voucher    (Orc/Troll)
14650 	Bon-cadeau (Camp Narache) 		~ Camp Narache Gift Voucher	   (Tauren)
14651 	Bon-cadeau (Le Glas) 			~ Deathknell Gift Voucher	   (Mort-vivant)
```
 
### _cette quête est lancée par l'objet associée selon la race du personnage:_
> Pour s'attribuer directement la quête (GM) **.quest add 14646**
```
5805	(Humain)
5841 	(Nain/Gnome)
5842 	(Elfe)
5843 	(Orc/Troll)
5844 	(Tauren)
5847 	(Mort-vivant)
```
 
### _cet objet est la récompense de la quête:_
> Pour activer directement en jeu (GM) **.additem 14646 1**
```
13582 1 	Laisse de zergling
13584 1 	Pierre de Diablo
13583 1 	Collier de panda
```
#

###### ToshiRaw_2026 
