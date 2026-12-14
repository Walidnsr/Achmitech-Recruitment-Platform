<p align="center">
  <img src=".github/readme/banner.svg" alt="Achmitech Recruitment Platform" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Vue.js-3-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/Vue_Router-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white"/>
</p>

---

## ✨ Le projet

**Achmitech** est une plateforme de recrutement qui **connecte les recruteurs aux candidats, en particulier aux freelances**. Je l'ai développée pendant mon stage chez **Adelphatech**. Ce dépôt contient le front-end en **Vue.js**.

<p align="center">
  <img src=".github/readme/tour.gif" alt="Visite animée d'Achmitech" width="92%"/>
</p>

## 🚀 Fonctionnalités

<table>
  <tr>
    <td width="50%" valign="top">

### 🏢 Côté recruteur
- Publication d'offres de mission
- Consultation des candidatures
- Gestion du profil entreprise
- Messagerie avec les candidats

</td>
    <td width="50%" valign="top">

### 👩‍💻 Côté candidat
- Recherche d'offres
- Candidature en un clic
- Profil et portfolio
- Messagerie directe avec les recruteurs

</td>
  </tr>
</table>

## 🖼️ Aperçu

<table>
  <tr>
    <td width="50%"><img src=".github/readme/shot-1.png" alt="Accueil"/><p align="center"><b>Accueil</b></p></td>
    <td width="50%"><img src=".github/readme/shot-2.png" alt="Offres"/><p align="center"><b>Offres</b></p></td>
  </tr>
  <tr>
    <td><img src=".github/readme/shot-3.png" alt="Candidatures"/><p align="center"><b>Candidatures</b></p></td>
    <td><img src=".github/readme/shot-4.png" alt="Messagerie"/><p align="center"><b>Messagerie</b></p></td>
  </tr>
  <tr>
    <td><img src=".github/readme/shot-5.png" alt="Profil"/><p align="center"><b>Profil</b></p></td>
    <td><img src=".github/readme/shot-6.png" alt="Inscription"/><p align="center"><b>Inscription</b></p></td>
  </tr>
</table>

## 🏗️ Structure

```mermaid
flowchart TD
    R[🧭 Vue Router] --> H[🏠 Accueil et vitrine]
    R --> AU[🔐 Connexion et inscription]
    R --> C[👩‍💻 Espace candidat]
    C --> O[📋 Offres]
    C --> AP[📨 Candidatures]
    C --> M[💬 Messagerie]
    C --> P[👤 Profil]
```

## 🛠️ Installation

```bash
git clone https://github.com/Walidnsr/Achmitech-Recruitment-Platform.git
cd Achmitech-Recruitment-Platform
npm install
npm run serve
```

Ouvrir **http://localhost:8080**.

## 👤 Auteur

**[Walid NASSIR ELHAK](https://github.com/Walidnsr)**, stage chez Adelphatech

<p align="center">
  <a href="https://www.linkedin.com/in/walid-nassir-elhak-0a4870224/"><img src="https://img.shields.io/badge/LinkedIn-Walid_NASSIR_ELHAK-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
</p>
