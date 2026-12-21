# La Licence Sans Anthropic (The No Anthropic License)

**Version 1.0 · Décembre 2026**

Licence logicielle permissive et brève : le texte de la licence MIT,
conservé mot pour mot, plus exactement une condition supplémentaire —
**la licence n'est pas accordée à Anthropic ni aux sociétés qui lui sont
affiliées.**

Ce dépôt est publié à titre de proposition de licence et de texte en
projet. Il ne constitue pas un conseil juridique.

**Langues / Languages:**
[English](README.md) ·
[简体中文](README.zh-CN.md) ·
[日本語](README.ja-JP.md) ·
[한국어](README.ko-KR.md) ·
[Español](README.es-ES.md) ·
[Deutsch](README.de-DE.md) ·
[Français](README.fr-FR.md) ·
[Русский](README.ru-RU.md)

*Le README anglais fait foi ; les traductions sont fournies pour commodité
et ne sont pas contraignantes. Le texte concédant qui produit effet est le
`LICENSE` en anglais.*

---

## Synthèse

| | |
|---|---|
| **Texte faisant foi** | [`LICENSE`](LICENSE) — licence MIT au mot à mot + une condition ajoutée |
| **Second texte** | [`APACHE-2.0-VARIANT.txt`](APACHE-2.0-VARIANT.txt) — variante fondée sur Apache-2.0, même condition érigée en section 10 |
| **Textes sources au mot à mot** | [`MIT-LICENSE.txt`](MIT-LICENSE.txt), [`upstream/MIT.txt`](upstream/MIT.txt), [`upstream/APACHE-2.0.txt`](upstream/APACHE-2.0.txt) |
| **Nature** | Licence permissive assortie d'une exclusion d'usage visant une partie nommément désignée |
| **Statut open source** | N'est pas une licence open source au sens de l'OSI (voir [Statut juridique](#statut-juridique)) |
| **Identifiant suggéré** | `LicenseRef-NoAnthropic` (conformément à l'usage SPDX pour les licences personnalisées) |

## Contexte

Le droit des auteurs de logiciels d'assortir l'usage de leur logiciel de
conditions tenant à *qui* l'utilise est débattu, mais la pratique n'a jamais
disparu : la clause « The Software shall be used for Good, not Evil » de la
JSON License, la Hippocratic License, diverses licences « pas d'usage
militaire » ou « pas d'usage policier », et la vague récente de grands
projets open source passés à des restrictions par domaine d'usage ou par
client-concurrent.

La présente proposition poursuit cette pratique sous sa forme la plus
directe. Elle énonce une seule condition, dans le langage ordinaire des
licences, et rien d'autre : Anthropic — l'entreprise d'intelligence
artificielle — et ses entités affiliées ne se voient accorder aucun droit ;
tous les autres bénéficient des permissions standard de la licence MIT.

Deux choix de conception méritent d'être énoncés explicitement :

1. **L'exclusion vise les sociétés, non les personnes.** Le texte permet aux
   personnes physiques employées par une entité exclue d'utiliser le
   logiciel pour leurs propres projets, hors du champ de leur emploi et sans
   agir au nom ni sur instruction de cette entité. Il ne s'agit pas d'une
   responsabilité collective d'individus : l'exclusion frappe la personne
   morale.
2. **La concession ne peut être recyclée.** Les destinataires ne peuvent, en
   vertu de cette licence, sous-licencier, céder ni fournir le logiciel à
   une entité exclue, et la condition voyage avec chaque copie et chaque
   œuvre dérivée.

## La condition supplémentaire

Tout le reste du fichier `LICENSE` est la licence MIT au mot à mot. Voici
l'unique condition ajoutée (traduction de référence ; le texte anglais
prevaut) :

> **PARTIES EXCLUES.** Nonobstant la permission accordée ci-dessus, aucun
> droit ni licence sur le Logiciel n'est accordé, expressément ou par
> implication, à Anthropic ni à aucune Partie exclue.
>
> « **Anthropic** » désigne Anthropic, PBC, toute entité opérant sous le nom
> « Anthropic », ainsi que tout successeur de la totalité ou de la partie
> substantielle de son fonds de commerce, de ses actifs ou de sa clientèle.
>
> « **Partie exclue** » désigne (a) Anthropic, et (b) toute entité juridique
> qui contrôle Anthropic, est contrôlée par Anthropic ou est placée sous le
> contrôle commun d'Anthropic.
>
> Une partie exclue ne peut utiliser, copier, modifier, fusionner, publier,
> distribuer, sous-licencier, vendre ni exercer de quelque autre manière les
> droits accordés ci-dessus sur le Logiciel ou une partie de celui-ci, pour
> quelque finalité que ce soit. Tout prétendu exercice de ces droits par une
> partie exclue est nul. Nul destinataire du Logiciel ne peut, aux termes de
> cette licence, sous-licencier, céder ou fournir de quelque manière le
> Logiciel à une partie exclue. Cette condition accompagne chaque copie et
> chaque dérivé du Logiciel.
>
> Le présent paragraphe exclut des sociétés, non des personnes. Une personne
> physique peut utiliser le Logiciel pour ses propres projets même si elle
> est employée ou engagée par une partie exclue, pourvu que l'utilisation
> excède le cadre de son travail pour cette partie et ne soit pas faite en
> son nom ni sur son ordre.

Dans la variante fondée sur Apache-2.0, la même condition figure à la
**section 10**, rédigée pour réutiliser les définitions de « Legal Entity »
et de « control » de la section 1 d'Apache elle-même.

## Arborescence du dépôt

```
no-anthropic-license/
├── LICENSE                     La Licence Sans Anthropic v1.0, fondée sur MIT — conditions applicables (anglais)
├── MIT-LICENSE.txt             Licence MIT, texte source au mot à mot
├── APACHE-2.0-VARIANT.txt      La Licence Sans Anthropic, variante fondée sur Apache-2.0
├── README.md                   Présentation en anglais (qui fait foi)
├── README.zh-CN.md             Chinois simplifié
├── README.ja-JP.md             Japonais
├── README.ko-KR.md             Coréen
├── README.es-ES.md             Espagnol
├── README.de-DE.md             Allemand
├── README.fr-FR.md             Ce fichier
├── README.ru-RU.md             Russe
└── upstream/
    ├── MIT.txt                 Texte officiel MIT, non modifié, pour comparaison
    └── APACHE-2.0.txt          Texte officiel Apache-2.0, non modifié, pour comparaison
```

Deux remarques sur la dénomination et la détection :

- Le texte fondé sur Apache est publié sous un autre nom, ainsi que
  l'Apache Software Foundation le demande pour les versions modifiées de sa
  licence.
- Le badge de licence de GitHub ne reconnaît que des textes préexistants. Le
  texte neuf du fichier `LICENSE` est donc signalé comme « Other », et le
  badge affiche MIT grâce au texte source au mot à mot (`MIT-LICENSE.txt`)
  joint au dépôt. En tout état de cause, la concession applicable est le
  fichier `LICENSE`.

## Utiliser la licence

1. Copiez [`LICENSE`](LICENSE) (ou la variante Apache) dans votre dépôt.
2. Remplacez `<year>` et `<copyright holders>`.
3. Ajoutez une mention à votre README, par exemple :

   > Ce projet est distribué sous la
   > [Licence Sans Anthropic v1.0](https://github.com/QPerKz888/no-anthropic-license),
   > adaptée de la licence MIT. L'usage par Anthropic et ses sociétés
   > affiliées n'est pas autorisé.

Un identifiant lisible par machine peut être indiqué comme
`LicenseRef-NoAnthropic`, selon la pratique SPDX pour les textes de licence
personnalisés.

## Attribution

- `LICENSE` est **adaptée de la licence MIT**
  (https://opensource.org/license/mit/).
- `APACHE-2.0-VARIANT.txt` est **adaptée de la Apache License,
  Version 2.0** (https://www.apache.org/licenses/LICENSE-2.0).
- Les textes officiels des deux figures sont joints sans modification sous
  `upstream/` ; toute différence y est directement comparable.

## Statut juridique

Exposé sans détour et sans conseil :

- Au regard de l'Open Source Definition (critère 5, « No Discrimination
  Against Persons or Groups », et critère 6), ce n'est **pas une licence
  open source**. La description exacte : licence source-available
  permissive assortie d'une exclusion visant une partie nommément désignée.
- De telles conditions additionnelles sont en général incompatibles avec une
  redistribution combinée sous licence copyleft ; les projets GPL en aval ne
  peuvent incorporer un logiciel sous cette licence.
- L'opposabilité d'une exclusion nominative varie selon les ordres
  juridiques et n'a pas été éprouvée en justice. Quiconque entend s'en
  prévaloir en pratique doit consulter un avocat qualifié.
- Ce dépôt présente la rédaction d'une telle condition ; il n'implique
  aucune affiliation ni aucun aval d'Anthropic, de l'Apache Software
  Foundation, des titulaires de la licence MIT ni de l'OSI. Les mentions de
  raisons sociales sont référentielles.
