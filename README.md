# OCP Laverie Assistant

Assistant virtuel intelligent (chatbot) développé lors de mon **stage d'initiation au Groupe OCP — site de Benguerir** (juillet 2025), au sein de l'équipe **IROC** (Integrated Remote Operation Center).

L'objectif : aider les techniciens de la laverie à trouver rapidement des informations techniques et des solutions lors des pannes, en s'appuyant sur la documentation officielle (manuels, procédures).

![Page d'accueil](captures/accueil.png)

---

## Fonctionnalités

- **Assistant intelligent** : répond aux questions sur les services de la laverie OCP Benguerir
- **Analyse de documents PDF** : upload de manuels et procédures, extraction automatique du contenu pour des réponses précises
- **Support multilingue** : français, anglais et arabe
- **Historique des conversations** : retour facile aux échanges précédents
- **Disponible 24/7**
- **Mode clair / sombre**

![Fonctionnalités](captures/fonctionnalites.png)

---

## Aperçu

### Conversation avec l'assistant
![Conversation](captures/conversation.png)

### Extrait du code (API d'accès aux fichiers, avec protection contre le path traversal)
![Code](captures/code.png)

---

## Technologies

| Partie | Outils |
|---|---|
| Front-end | Next.js 15, React 19, TypeScript |
| Interface | TailwindCSS, shadcn/ui, Radix UI |
| Back-end | API Routes Next.js |
| IA | Llama 3.1 8B Instant via l'API Groq |
| Documents | pdf-parse |
| Robustesse | Gestion des erreurs, sécurisation des fichiers, logs |

---

## Ce que j'ai réalisé

- Analyse des besoins de l'équipe IROC
- Conception et développement de l'interface conversationnelle
- Intégration du modèle de langage et du support multilingue
- Module d'upload et d'analyse de documents PDF
- Gestion des erreurs et sécurisation des fichiers
- Tests de performance et validation fonctionnelle

---

## Perspectives

- Déploiement cloud avec Docker / Kubernetes
- Base de données interne pour l'historique des pannes et solutions
- Connexion à un système de ticketing
- Version mobile pour une utilisation sur le terrain

---

## Code source

Le code source est **privé**. Il est disponible sur demande.

---

**Aya Moumen** — DUT Ingénierie des Données, École Supérieure de Technologie d'El Kelâa des Sraghna (ESTK), Université Cadi Ayyad
