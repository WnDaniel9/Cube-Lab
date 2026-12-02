<div align="center">

# WD Cube Lab

**Um cubo mágico 3D interativo para girar, embaralhar e resolver direto no navegador.**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-1a1a1a?style=for-the-badge&logo=typescript&logoColor=3178C6)
![Three.js](https://img.shields.io/badge/Three.js-1a1a1a?style=for-the-badge&logo=threedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-1a1a1a?style=for-the-badge&logo=vite&logoColor=FFD62E)
![Licença MIT](https://img.shields.io/badge/licença-MIT-4ee58b?style=for-the-badge)

[Ver demo](https://cube-lab-wn.vercel.app/) · [Portfólio](https://danielwnsite.vercel.app/) · [Reportar um problema](https://github.com/WnDaniel9/wd-cube-lab/issues)

<img src="docs/01-menu.png" alt="Tela inicial do WD Cube Lab" width="900" />

</div>

---

## Sobre o projeto

O **WD Cube Lab** é um cubo mágico 3D feito para rodar no navegador, sem instalação e sem cadastro. Você gira as camadas arrastando as peças com o mouse ou o dedo, explora o cubo de qualquer ângulo e escolhe entre praticar livremente ou encarar um desafio contra o tempo.

O projeto combina um cubo renderizado com **Three.js** (via React Three Fiber), uma interface em React e TypeScript, e um sistema de recordes salvo no próprio navegador.

## Funcionalidades

**Cubo 3D**
- Cubo interativo renderizado em 3D, com sombras e peças arredondadas
- **Segure uma peça e arraste** para girar uma camada
- **Arraste o espaço vazio** para orbitar a câmera e ver outras faces, com zoom limitado para não perder o cubo de vista
- Animação suave a cada giro e detecção automática de quando o cubo é resolvido
- Confete ao concluir o desafio

**Dois modos de jogo**
- **Modo livre:** pratique sem pressão. Embaralhe, desfaça jogadas e reinicie quando quiser.
- **Contra o tempo:** o cubo chega embaralhado com 18 movimentos, sem repetir a mesma face em sequência. O cronômetro começa no seu primeiro movimento. Ao resolver, o tempo e o número de movimentos podem virar novos recordes.

**Acompanhamento**
- **Histórico de movimentos** em notação padrão (U, D, L, R, F, B), com botão para copiar a sequência
- Contador de movimentos, cronômetro e mensagens de status em tempo real
- **Recordes locais:** melhor tempo, menos movimentos e total de cubos resolvidos
- **Controles alternativos:** 12 botões de giro (U, U′, D, D′, L, L′, R, R′, F, F′, B, B′) para quem prefere clicar em vez de arrastar

**Experiência**
- Tutorial "Como jogar" na primeira visita, que pode ser reaberto pelo menu
- Transições suaves entre as telas
- Página de contato com formulário que abre o seu e-mail com a mensagem pronta
- Layout responsivo, para computador e celular

## Capturas de tela

<table>
  <tr>
    <td><img src="docs/02-modo-livre.png" alt="Modo livre com o cubo embaralhado" /></td>
    <td><img src="docs/03-contra-o-tempo.png" alt="Modo contra o tempo" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Modo livre</sub></td>
    <td align="center"><sub>Contra o tempo, com recordes</sub></td>
  </tr>
  <tr>
    <td><img src="docs/04-tutorial.png" alt="Tutorial Como jogar" /></td>
    <td align="center"><img src="docs/05-mobile.png" alt="Versão mobile" width="230" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Tutorial "Como jogar"</sub></td>
    <td align="center"><sub>Versão mobile</sub></td>
  </tr>
</table>

## Como jogar

1. Na tela inicial, escolha entre **Modo livre** e **Contra o tempo**.
2. **Segure uma peça colorida e arraste** na direção desejada para girar uma camada.
3. **Arraste uma área vazia** ao redor do cubo para ver outras faces.
4. Acompanhe os movimentos no histórico. Use **Desfazer** para voltar uma jogada ou **Reiniciar** para recomeçar.
5. No modo contra o tempo, clique em **Nova partida** para receber um cubo embaralhado e comece quando estiver pronto.

### Notação dos movimentos

| Letra | Face girada | Com ′ |
| --- | --- | --- |
| **U** | Cima (*Up*) | Sentido inverso |
| **D** | Baixo (*Down*) | Sentido inverso |
| **L** | Esquerda (*Left*) | Sentido inverso |
| **R** | Direita (*Right*) | Sentido inverso |
| **F** | Frente (*Front*) | Sentido inverso |
| **B** | Trás (*Back*) | Sentido inverso |

## Tecnologias

- [React](https://react.dev/) e [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vitejs.dev/) para desenvolvimento e build
- [Three.js](https://threejs.org/) com [React Three Fiber](https://r3f.docs.pmnd.rs/) e [Drei](https://github.com/pmndrs/drei) para a cena 3D (`OrbitControls`, `RoundedBox`, `ContactShadows`)
- [canvas-confetti](https://github.com/catdad/canvas-confetti) para a comemoração
- [React Icons](https://react-icons.github.io/react-icons/) nos ícones da página de contato
- CSS puro, com as fontes Poppins e Fira Code

## Como rodar localmente

Pré-requisito: [Node.js](https://nodejs.org/) 18 ou superior.

```bash
# clonar o repositório
git clone https://github.com/WnDaniel9/wd-cube-lab.git
cd wd-cube-lab

# instalar as dependências
npm install

# iniciar o servidor de desenvolvimento
npm run dev
```

Para gerar a versão de produção:

```bash
npm run build
npm run preview
```

## Estrutura do projeto

```
src/
├── components/
│   ├── ContactPage.tsx     # Página de contato e rodapé
│   ├── CubeScene.tsx       # Cena 3D, regras do jogo, cronômetro e recordes
│   ├── MoveHistory.tsx     # Histórico de movimentos com cópia da sequência
│   ├── TutorialModal.tsx   # Janela "Como jogar"
│   └── TutorialModal.css
├── types/
│   └── game.ts             # Tipos do modo de jogo
├── App.tsx                 # Menu inicial, navegação entre telas e transições
├── App.css
├── index.css               # Estilos globais
└── main.tsx
```

## Dados e privacidade

Nada sai do seu navegador. Os recordes (`wd-cube-records`) e a informação de que você já viu o tutorial (`wd-cube-tutorial-seen`) ficam no `localStorage`. Limpar os dados do site apaga os dois.

## Próximos passos

- [ ] Algoritmo que mostra o passo a passo para resolver o cubo
- [ ] Ranking online dos melhores tempos
- [ ] Outros tamanhos de cubo, como 2x2 e 4x4
- [ ] Atalhos de teclado para os giros

## Autor

**Winicius Daniel**

- Portfólio: [danielwnsite.vercel.app](https://danielwnsite.vercel.app/)
- LinkedIn: [winicius-daniel](https://linkedin.com/in/winicius-daniel-89b4a7279)
- GitHub: [@WnDaniel9](https://github.com/WnDaniel9)

Se o projeto foi útil ou interessante para você, deixe uma estrela no repositório.

## Licença

Distribuído sob a licença MIT. Veja o arquivo `LICENSE` para mais informações.
