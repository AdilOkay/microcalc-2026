# MicroCalc 2026

3 calculateurs statiques pour micro-entrepreneurs francais. Un seul fichier `index.html` :
CSS inline, JS inline, zero dependance, zero serveur, zero compte, zero cookie.
Deployable tel quel sur GitHub Pages.

1. **Plafond de chiffre d'affaires micro** (BIC vente, BIC services, BNC, activite mixte)
2. **Franchise en base de TVA** (seuils normaux et majores 2026)
3. **TJM indicatif** (CA annuel cible, jours factures, taux micro-social reel 2026)

Tous les calculs s'executent dans le navigateur. Aucune donnee transmise.

## Deploiement GitHub Pages

1. Creer un repo public, pousser `index.html` et ce `README.md` a la racine.
2. Settings, Pages, Source : branche `main`, dossier `/ (root)`.
3. La page est servie sur `https://<user>.github.io/<repo>/`.

## Sources de chaque constante (verifiees le 09/07/2026)

Toutes les valeurs ci-dessous sont hard-codees dans `index.html` (blocs `SEUILS_MICRO`,
`SEUILS_TVA`, `PROFILS_TJM`). Chacune a ete verifiee sur une source primaire
(legifrance.gouv.fr ou service-public.fr). Aucune valeur HYPOTHESE dans cette version.

### Plafonds micro-entreprise 2026-2028

| Constante | Valeur | Source | Date |
|---|---|---|---|
| Vente de marchandises, hebergement (BIC) | 203 100 EUR | [service-public.fr A18813](https://entreprendre.service-public.gouv.fr/actualites/A18813) citant l'arrete du 27 janvier 2026 ; [art. 50-0 CGI, Legifrance](https://www.legifrance.gouv.fr/codes/id/LEGISCTA000006199553) | page publiee le 26/02/2026 ; article consulte le 09/07/2026 |
| Prestations de services (BIC) et professions liberales (BNC) | 83 600 EUR | idem | idem |
| Activite mixte : CA global / dont services | 203 100 EUR / 83 600 EUR | idem | idem |
| Regle de sortie : 2 annees consecutives de depassement, bascule au 1er janvier suivant | (regle) | [service-public.fr F32353](https://entreprendre.service-public.gouv.fr/vosdroits/F32353) | verifie le 21/02/2026 |

Non couvert : meubles de tourisme non classes (seuil 15 000 EUR, art. 50-0 CGI, 1 bis).

### Franchise en base de TVA 2026

| Constante | Valeur | Source | Date |
|---|---|---|---|
| Biens et hebergement : seuil normal / majore | 85 000 EUR / 93 500 EUR | [art. 293 B CGI, Legifrance](https://www.legifrance.gouv.fr/codes/id/LEGISCTA000006162567/), version issue des lois n. 2025-127 (14/02/2025) et n. 2025-1044 (03/11/2025) ; [service-public.fr F21746](https://entreprendre.service-public.gouv.fr/vosdroits/F21746) | F21746 mis a jour le 01/01/2026 ; Legifrance consulte le 09/07/2026 |
| Services : seuil normal / majore | 37 500 EUR / 41 250 EUR | idem | idem |
| Reforme du seuil unique 25 000 EUR : abandonnee | (regle) | loi n. 2025-1044 du 03/11/2025 ; F21746 | 01/01/2026 |
| Depassement du seuil majore en cours d'annee : TVA due des le 1er jour du depassement | (regle) | F21746 | 01/01/2026 |
| Depassement du seuil normal sur l'annee : TVA a compter du 1er janvier suivant | (regle) | F21746 | 01/01/2026 |

Non couvert : regimes speciaux avocats, auteurs, artistes-interpretes (50 000 / 55 000 et
35 000 / 38 500 EUR) ; DOM.

### Taux micro-social 2026 et CFP

| Constante | Valeur | Source | Date |
|---|---|---|---|
| Vente de marchandises (BIC) | 12,3 % (13,3 % avec versement liberatoire) | [service-public.fr F36232](https://entreprendre.service-public.gouv.fr/vosdroits/F36232) | mis a jour le 01/01/2026 |
| Prestations de services (BIC) | 21,2 % (22,9 % avec VL) | idem | idem |
| Liberale BNC hors Cipav | 25,6 % (27,8 % avec VL) | F36232 ; taux fixe par le decret n. 2025-943 du 08/09/2025 (au lieu des 26,1 % initialement prevus) | idem |
| Liberale BNC Cipav | 23,2 % (25,4 % avec VL) | F36232 | idem |
| CFP commerciale / artisanale / liberale | 0,1 % / 0,3 % / 0,2 % | [service-public.fr F23459](https://entreprendre.service-public.gouv.fr/vosdroits/F23459) | consulte le 09/07/2026 |

Non inclus dans le calcul TJM : impot sur le revenu au bareme, taxes consulaires (CCI, CMA),
CFE, ACRE, mutuelle, prevoyance, retraite facultative.

## Exemples de verification (calcul manuel contre la source)

### Calculateur 1 : plafond micro

| Entrees | Resultat attendu | Verification |
|---|---|---|
| BNC, CA 60 000 | Dans le plafond ; marge 23 600 EUR | 83 600 - 60 000 = 23 600 |
| Vente, CA 210 000 | Depassement de 6 900 EUR ; micro conserve la 1re annee | 210 000 - 203 100 = 6 900 |

### Calculateur 2 : franchise TVA

| Entrees | Resultat attendu | Verification |
|---|---|---|
| Services, CA 2025 = 30 000, CA 2026 = 39 000 | Franchise maintenue en 2026 (39 000 <= 41 250), TVA au 01/01/2027 | 30 000 <= 37 500 (franchise en 2026) ; 37 500 < 39 000 <= 41 250 |
| Biens, CA 2025 = 80 000, CA 2026 = 95 000 | TVA due des le 1er jour du depassement | 80 000 <= 85 000 mais 95 000 > 93 500 |

### Calculateur 3 : TJM

| Entrees | Resultat attendu | Verification |
|---|---|---|
| BNC hors Cipav, CA 60 000, 200 jours, sans VL | TJM 300,00 EUR ; taux 25,8 % ; charges 15 480 EUR ; net 44 520 EUR (222,60 EUR/j) | 60 000 / 200 = 300 ; 25,6 + 0,2 = 25,8 ; 60 000 x 0,258 = 15 480 |
| Services commerciaux BIC, CA 45 000, 180 jours, avec VL | TJM 250,00 EUR ; taux 23,0 % ; charges 10 350 EUR ; net 34 650 EUR (192,50 EUR/j) | 45 000 / 180 = 250 ; 21,2 + 1,7 + 0,1 = 23,0 ; 45 000 x 0,23 = 10 350 |

## Procedure de mise a jour annuelle

A faire chaque debut janvier (et apres chaque loi de finances) :

1. **Plafonds micro** : verifier [art. 50-0 CGI](https://www.legifrance.gouv.fr/codes/id/LEGISCTA000006199553)
   (revalorisation triennale : prochaine attendue pour 2029) et la page seuils de
   entreprendre.service-public.gouv.fr. Mettre a jour `SEUILS_MICRO` et les textes des sections 1 et Sources.
2. **TVA** : ATTENTION, l'art. 293 B du CGI est abroge au 01/09/2026 (ordonnance n. 2025-1247,
   recodification de la TVA). Retrouver la nouvelle reference dans le code recodifie via
   [service-public.fr F21746](https://entreprendre.service-public.gouv.fr/vosdroits/F21746),
   mettre a jour `SEUILS_TVA`, la mention de facturation et les liens Sources.
3. **Taux micro-social** : verifier [F36232](https://entreprendre.service-public.gouv.fr/vosdroits/F36232)
   (les taux BNC ont change chaque annee depuis 2024 : surveiller les decrets de septembre).
   Mettre a jour `PROFILS_TJM` (cotis, vl) et les libelles du `select` du calculateur 3.
4. **CFP** : verifier [F23459](https://entreprendre.service-public.gouv.fr/vosdroits/F23459). Mettre a jour `cfp`.
5. Rejouer les 6 exemples de verification ci-dessus (recalcul manuel d'abord, page ensuite).
6. Mettre a jour toutes les annees affichees (title, meta description, H1, badges, verdicts TVA
   "01/01/2027", dates de verification) : rechercher "2026" et "2027" dans `index.html`.
7. Toute valeur non retrouvee en source primaire : la marquer HYPOTHESE dans le code ET
   visiblement sur la page, jamais la laisser passer pour verifiee.

## Licence

MIT.
