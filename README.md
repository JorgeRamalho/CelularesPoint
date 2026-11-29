# Point Celular

Vitrine da loja Point Celular para quem compara smartphones, capas, películas e fones antes de pedir um orçamento.

🌐 **Site:** [https://celulares-point.vercel.app/](https://celulares-point.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/CelularesPoint](https://github.com/JorgeRamalho/CelularesPoint)

## Sobre

A Point Celular reúne, em uma página, o catálogo da loja, as fichas dos principais smartphones e os serviços de instalação, assistência e troca de aparelho. O visitante filtra os produtos, abre os detalhes e envia uma mensagem pelo formulário. O repositório guarda o site estático que está no ar e a mesma vitrine refeita em React.

## Funcionalidades

- Catálogo com filtro por smartphones, capas, películas e áudio, preço em reais e janela de detalhes de cada item
- Seção dos principais modelos montada a partir de `js/smartphoneCatalog.js`, com câmera, tela, desempenho, conectividade e ecossistema
- Blocos do ecossistema da loja, barras de especificações, serviços, depoimentos em carrossel e perguntas frequentes
- Formulário de contato que exige nome, e-mail, assunto e mensagem e confere o formato do e-mail; o envio é simulado no navegador
- Menu para celular, rolagem suave, contadores da abertura, faixa de marcas e aviso ao pedir orçamento

## Tecnologias

- HTML, CSS e JavaScript no site da raiz
- React 19 e TypeScript na pasta `react-app/`
- Vite, com os scripts `dev`, `build`, `lint` e `preview`

## Como executar

O site publicado é o da raiz. Depois de clonar, abra `index.html` no navegador ou sirva a pasta:

```bash
git clone https://github.com/JorgeRamalho/CelularesPoint.git
cd CelularesPoint
python3 -m http.server 8080
```

A página fica em `http://localhost:8080`.

A versão em React usa os scripts de `react-app/package.json`. A porta padrão do Vite neste projeto é 5173:

```bash
cd react-app
npm install
npm run dev
```

O aplicativo abre em `http://localhost:5173`.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página do site estático |
| `css/style.css` | Estilos do site estático |
| `js/` | Menu, filtros, janela de detalhes, fichas dos modelos e formulário |
| `data/smartphone-catalog.json` | Cópia em JSON das fichas dos smartphones |
| `assets/images/` | Fotos de referência dos produtos |
| `react-app/` | A mesma vitrine em React, TypeScript e Vite |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
