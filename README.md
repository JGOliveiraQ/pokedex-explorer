<div align="center">

# Pokédex Explorer

**Aplicativo mobile de Pokédex construído com React Native, Expo e TypeScript.**

![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PokeAPI](https://img.shields.io/badge/PokeAPI-EF5350?style=for-the-badge&logo=pokemon&logoColor=white)

</div>

## Sobre

Aplicativo mobile que apresenta uma Pokédex consumindo dados da [PokeAPI](https://pokeapi.co/). O usuário pode navegar pelo catálogo, buscar por nome ou número, abrir detalhes e salvar favoritos localmente.

## Funcionalidades

- Listagem paginada de Pokémon.
- Busca por nome ou número.
- Atualização por pull-to-refresh.
- Imagens oficiais e tipos de cada Pokémon.
- Navegação entre catálogo, detalhes e favoritos.
- Favoritos persistidos localmente com AsyncStorage.
- Interface construída com React Native Paper.
- Estados de carregamento, erro e lista vazia.

## Stack

| Tecnologia | Uso |
|---|---|
| React Native 0.88 | Interface mobile |
| Expo SDK 58 | Tooling e execução |
| TypeScript | Tipagem |
| React Navigation | Navegação em stack |
| React Native Paper | Componentes visuais |
| AsyncStorage | Persistência de favoritos |
| PokeAPI | Fonte de dados |

## Estrutura

```text
.
├── App.tsx
├── index.ts
├── src/
│   ├── FavoritesContext.tsx
│   ├── screens/
│   │   ├── HomeScreen.tsx
│   │   ├── DetailsScreen.tsx
│   │   └── FavoritesScreen.tsx
│   ├── theme.ts
│   └── types.ts
├── assets/
├── app.json
└── package.json
```

## Como executar

### Pré-requisitos

- Node.js 18+
- Expo Go no celular ou um emulador Android/iOS

### Instalação

```bash
git clone https://github.com/JGOliveiraQ/pokedex-explorer.git
cd pokedex-explorer
npm install
```

### Executar

```bash
npm start
```

Escaneie o QR Code com o Expo Go ou use:

```bash
npm run android
npm run ios
npm run web
```

## Integração com a PokeAPI

A aplicação consome os endpoints públicos da PokeAPI:

- `GET /api/v2/pokemon?limit=...&offset=...` — listagem paginada.
- `GET /api/v2/pokemon/{id}` — detalhes, tipos e sprites.

Não é necessário cadastrar chave de API.

## Observações

- Os favoritos ficam apenas no dispositivo (AsyncStorage), sem backend.
- O projeto usa o template Expo com TypeScript.
- O arquivo `LICENSE` pertence ao template original do Expo (MIT).

---

Projeto acadêmico desenvolvido para a disciplina de desenvolvimento mobile.
