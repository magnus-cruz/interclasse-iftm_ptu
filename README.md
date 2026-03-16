# Interclasse IFTM Paracatu 2025

Site do evento Interclasse 2025 do IFTM Campus Paracatu, com pagina inicial institucional, galeria de fotos e uma pagina de horarios de jogos com suporte a visualizacao e edicao (modo admin).

## Visao geral

O projeto e um site estatico hospedavel no Firebase Hosting, desenvolvido com:

- HTML
- CSS
- JavaScript
- JSON para dados dos horarios

## Funcionalidades

- Pagina inicial (`public/index.html`) com:
- Navegacao responsiva (menu hamburguer no mobile)
- Secao sobre o evento
- Cards de modalidades esportivas
- Modais com informacoes
- Galeria com carrossel de imagens
- Efeitos visuais (parallax, scroll suave e animacoes de entrada)

- Pagina de horarios (`public/horarios.html`) com:
- Renderizacao dos jogos a partir de JSON
- Barra de controles para edicao quando `?admin=true`
- Importacao e exportacao de JSON
- Persistencia local com `localStorage`
- Fallback para dados padrao quando necessario

## Estrutura de pastas

```text
firebase.json
public/
  index.html
  horarios.html
  Estilos completos/
    CSS/
      Styles.css
      horario.css
    JS/
      script.js
      horarios.js
    JSON/
      datasite-data.json
    IMG/
```

## Como executar localmente

1. Abra o projeto no VS Code.
2. Sirva a pasta `public` com um servidor estatico.
3. Acesse:
- `index.html` para a pagina principal.
- `horarios.html` para a tabela de jogos.
- `horarios.html?admin=true` para habilitar modo de edicao.

## Deploy (Firebase Hosting)

O projeto possui arquivo `firebase.json`, permitindo deploy via Firebase Hosting.

Passos comuns:

1. Instalar Firebase CLI:
```bash
npm install -g firebase-tools
```
2. Fazer login:
```bash
firebase login
```
3. Publicar:
```bash
firebase deploy
```

## Autor

Projeto Interclasse IFTM Paracatu.
