# Pendule inversé rotatif — commande par retour d'état et swing-up

Projet de fin de session du cours **GEN1743 – Commande numérique** (UQO, hiver 2026), réalisé en équipe de 2 avec **Ariel Toussaint Bekobo Nguedi**, sur le banc **Quanser SRV02 + ROTPEN**.

## English summary

Rotary inverted pendulum on a Quanser SRV02 + ROTPEN bench: an energy-based swing-up brings the pendulum from hanging to upright, then a state-feedback controller (pole placement) keeps it balanced.

Approach: Euler–Lagrange modelling, linearized 4-state model, controllability check, gain computed via the companion form and verified with MATLAB place(); automatic switch to balance control when |α| < 12°.
Results on the real bench: max pendulum deviation 8.5° (spec < 15°), max motor voltage 3.7 V (spec < 10 V), consistent with simulation.
Tools: MATLAB, Simulink, QUARC (real-time).

Team project (2 students), Digital Control (GEN1743), Université du Québec en Outaouais, Winter 2026.
## 

L'objectif : amener un pendule de sa position pendante jusqu'à la verticale (swing-up), puis le maintenir en équilibre avec un contrôleur par retour d'état, d'abord en simulation MATLAB/Simulink, puis sur le système réel.

<p align="center"><img src="swingup.gif" width="300" alt="Swing-up puis équilibre sur le banc Quanser"><br><em>Sur le banc réel : le pendule part de la position pendante, se redresse (swing-up) puis reste en équilibre. Accéléré 1,5×. <a href="swingup_extrait.mp4">Extrait vidéo</a></em></p>

## Résultats

| | Spécification | Mesuré |
|---|---|---|
| Déviation max. du pendule \|α\| | < 15° | **8,5°** |
| Tension max. du moteur \|Vm\| | < 10 V | **3,7 V** |
| Pôles en boucle fermée | ζ = 0,7, ωn = 4 rad/s | −2,8 ± 2,856j, −30, −40 |
| Gain de retour d'état K | — | [−5,26 ; 28,16 ; −2,76 ; 3,22] |

- Le pendule se redresse seul depuis la position pendante, puis le contrôleur de balance prend le relais automatiquement lorsque |α| < 12°.
- En équilibre, il suit une consigne de ±20° sur le bras rotatif.
- Les résultats sur le banc réel concordent avec la simulation.

![Mesures en équilibre : angle du pendule α et tension moteur Vm](balance_mesures.png)

```mermaid
flowchart LR
    REF["Consigne du bras<br/>θ = ±20°"] --> K
    SW{"Pendule proche<br/>de la verticale ?<br/>abs(α) < 12°"}
    SW -- non --> SU["Swing-up<br/>basé sur l'énergie"]
    SW -- oui --> K["Retour d'état<br/>u = −K·x"]
    SU --> MOT["Moteur SRV02<br/>+ bras rotatif"]
    K --> MOT
    MOT --> PEN["Pendule ROTPEN"]
    PEN -- "θ, α mesurés<br/>(encodeurs)" --> SW
```

## Démarche

1. **Modélisation** : équations du mouvement par Euler-Lagrange, linéarisation autour de la verticale, modèle d'état 4×4 (θ, α, θ̇, α̇) incluant la dynamique du moteur. En boucle ouverte, le système a un pôle instable.
2. **Contrôlabilité** : la matrice de contrôlabilité est de rang 4, donc tous les pôles peuvent être placés.
3. **Placement de pôles** : passage par la forme compagne (matrice de transformation W), calcul de K, puis vérification avec `place()` de MATLAB.
4. **Calibration du banc** : vérification des conventions de signe et des encodeurs.
5. **Swing-up** : contrôleur non linéaire basé sur l'énergie (Er ≈ 0,42 J, μ = 6, u_max = 10 m/s²) avec commutation automatique vers le contrôleur de balance.
6. **Analyse** : scripts MATLAB pour tracer les réponses et calculer la déviation et la tension max. et RMS.

![Contrôleur swing-up basé sur l'énergie (Simulink)](swingup_simulink.png)

## Contenu du dépôt

| Fichier | Contenu |
|---|---|
| `ROTPEN_ABCD_eqns_student.m` | Modèle d'état (A, B, C, D), pôles en boucle ouverte, contrôlabilité |
| `d_pole_placement_student.m` | Placement de pôles par forme compagne, calcul de K |
| `calcul_poles.m` | Vérification des pôles et du gain avec `place()` |
| `trace_reponse_bras_et_tension_moteur.m` | Tracés θ, α, Vm et indicateurs max/RMS |
| `deviation_p.m` | Déviation max. du pendule et tension max. |
| `q_rotpen_*_student.mdl` | Modèles Simulink : modélisation, balance et swing-up |
| `Rapport_Pendule_Inverse_Rotatif.pdf` | Rapport complet (39 pages) |
| `Presentation_Pendule_Inverse_Rotatif.pdf` | Diapositives de la présentation |
| `swingup.gif`, `swingup_extrait.mp4` | GIF et extrait vidéo des essais |

> Les scripts de configuration fournis par Quanser (`setup_rotpen.m`, `config_srv02.m`, `config_sp.m`, etc.) ne sont pas inclus : ils sont distribués avec le matériel de laboratoire Quanser. Pour exécuter le projet, lancez `setup_rotpen.m` de Quanser, qui appelle les scripts de ce dépôt.

## Outils

MATLAB · Simulink · QUARC (temps réel) · Quanser SRV02 / ROTPEN

## Équipe

- **Durrice Lea Tahoc Wokam** — étudiante en génie informatique, UQO · [Portfolio](https://anonymouscandela.github.io) · [LinkedIn](https://www.linkedin.com/in/durriceleatahocwokam)
- **Ariel Toussaint Bekobo Nguedi**
