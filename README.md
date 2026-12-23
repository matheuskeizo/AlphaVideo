# Alpha Video Maker

Site institucional da **Alpha Video Maker**, produtora de vídeo de São Paulo que trabalha com filmagem aérea e conteúdo para obras, imóveis, empresas e publicidade.

## Sobre o projeto

Quem contrata uma produtora quer ver o trabalho antes de conversar. O site parte dessa ideia: a imagem vem primeiro, o texto é curto e o contato fica sempre por perto.

Cada serviço tem uma página própria, com o que é entregue, os equipamentos usados, para quem é indicado e um vídeo. Se a pessoa gostar, o link de contato abre o WhatsApp com a mensagem já escrita.

## O que o site tem

- **Página inicial** com apresentação da marca e cards para os quatro serviços
- **Páginas de serviço** para Construções, Imóveis, Institucional e Publicidade, cada uma com vídeo do YouTube incorporado
- **Página Sobre** com abas que trocam o conteúdo sem recarregar a página
- **Contato direto** por WhatsApp, Instagram e YouTube
- **Layout responsivo** para celular, tablet e desktop

## Telas

| Serviços | Construções |
| :---: | :---: |
| ![Cards de serviços na página inicial](docs/servicos.jpg) | ![Página do serviço de construções](docs/construcoes.jpg) |

| Sobre | Celular |
| :---: | :---: |
| ![Página Sobre com abas](docs/sobre.jpg) | <img src="docs/home-mobile.jpg" alt="Página inicial no celular" width="220"> |

## Tecnologias

| Tecnologia | Onde entra |
| --- | --- |
| HTML5 | Estrutura das seis páginas |
| CSS3 | Flexbox, variáveis, animações e media queries, com uma folha de estilo por página |
| JavaScript puro | Abas da página Sobre: troca de conteúdo, botão ativo e animação de entrada |
| Bootstrap 5.3 e Bootstrap Icons | Menus suspensos e ícones da página inicial |
| Google Fonts | Poppins e Inter |

O projeto não usa framework nem etapa de build. Para um site de conteúdo estático, isso deixa o código simples de ler, manter e publicar em qualquer hospedagem.

## Como rodar

Você precisa do Git e de um servidor local. O exemplo usa o Python 3:

```bash
git clone --depth 1 https://github.com/matheuskeizo/AlphaVideo.git
cd AlphaVideo
python3 -m http.server 8000
```

Depois, acesse <http://localhost:8000>. No Windows, o comando pode ser `python` em vez de `python3`. A extensão Live Server do VS Code também funciona.

> Abrir o `index.html` com dois cliques não carrega os estilos, porque os caminhos partem da raiz do site (`/css`, `/images`). O download pode demorar um pouco, já que as imagens estão em 8K.

## Estrutura

```text
AlphaVideo/
├── index.html          # Página inicial
├── sobre.html          # Quem somos e serviços
├── construcao.html     # Serviço: Construções
├── imoveis.html        # Serviço: Imóveis
├── eventos.html        # Serviço: Institucional
├── publicidade.html    # Serviço: Publicidade
├── css/                # Uma folha de estilo por página
├── js/                 # Scripts
├── images/             # Logo e fotos
└── docs/               # Capturas de tela deste README
```

## Próximos passos

- [ ] Converter as imagens 8K para WebP em tamanhos menores, para acelerar o carregamento
- [ ] Reunir em um único arquivo o CSS que se repete nas páginas de serviço
- [ ] Melhorar SEO e acessibilidade: meta descriptions, Open Graph e navegação por teclado

## Autor

Desenvolvido por **Matheus** · [@matheuskeizo](https://github.com/matheuskeizo)

Conheça a Alpha Video Maker no [Instagram](https://www.instagram.com/alphavideofc) e no [YouTube](https://www.youtube.com/@AlphaV%C3%ADdeoMaker).
