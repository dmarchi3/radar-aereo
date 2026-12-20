# Radar Aéreo

Projeto experimental de uma interface web que simula um radar de tráfego aéreo.

## Estado atual

Esta versão é um protótipo visual. As aeronaves, identificações, altitudes e rotas exibidas são **dados fictícios/simulados**. O projeto ainda não consulta dados reais de tráfego aéreo.

## Funcionalidades

- Visualização em radar circular e mapa geográfico.
- Ponto central configurável por coordenadas.
- Raio de observação configurável.
- Tema visual verde ou âmbar.
- Símbolos de aeronaves orientados pelo rumo.
- Etiquetas com identificação, altitude em pés e rota simulada.
- Posicionamento automático das etiquetas para reduzir sobreposições.

## Como executar localmente

Abra `index.html` em um navegador moderno. O modo de mapa requer conexão com a internet para carregar os dados cartográficos.

## Publicar com GitHub Pages

1. Crie um repositório público chamado `radar-aereo`.
2. Envie `index.html`, `README.md` e `.nojekyll` para a raiz da branch `main`.
3. No repositório, acesse **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/(root)`, depois clique em **Save**.
6. Aguarde a publicação. O endereço será semelhante a `https://SEU-USUARIO.github.io/radar-aereo/`.

## Fontes e atribuições

O mapa utiliza a biblioteca Leaflet e os tiles do OpenStreetMap, conforme configurado no código. Respeite as condições de uso e atribuição dos respectivos serviços.

## Próximas etapas

- Integrar uma fonte de dados ADS-B/aviação real, respeitando suas condições de uso e limites.
- Distinguir claramente dados reais de dados simulados.
- Implementar um serviço intermediário para proteger credenciais de APIs, caso necessário.

## Aviso

Este projeto é demonstrativo e não deve ser utilizado para navegação, separação de tráfego, tomada de decisões operacionais ou qualquer finalidade de segurança aérea.
