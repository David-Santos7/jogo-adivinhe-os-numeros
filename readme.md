# 🎮 Jogo do Número Secreto

Um mini game interativo desenvolvido com **HTML**, **CSS** e **JavaScript**, no qual o jogador deve adivinhar o número secreto sorteado pelo sistema.  
O projeto inclui integração com a API **ResponsiveVoice** para transformar o texto das mensagens em voz — tornando a experiência mais dinâmica e acessível. 🔊  

---

## 🚀 Funcionalidades

- 🔢 Gera um número aleatório entre **1 e 10**.  
- 💬 Informa se o número secreto é **maior ou menor** que o chute.  
- 🧠 Exibe o número de tentativas realizadas.  
- 🔁 Possui botão para **reiniciar o jogo**.  
- 🗣️ Leitura automática das mensagens com **voz em português brasileiro**.  
- 🎨 Layout responsivo e estilizado com **gradiente de fundo**, sombras e tipografia moderna.  

---

## 🧩 Tecnologias Utilizadas

- **HTML5**  
- **CSS3**  
- **JavaScript (ES6)**  
- **ResponsiveVoice API** (para síntese de voz)  
- **Google Fonts**: *Chakra Petch* e *Inter*

---

## 📁 Estrutura de Pastas


1. Abra o arquivo **index.html** no seu navegador.  
2. Ouça ou leia a mensagem inicial:  
   > “Jogo do número secreto é. Escolha um número entre 1 e 10.”  
3. Digite um número no campo e clique em **“Chutar”**.  
4. O jogo informará se o número secreto é **maior** ou **menor**.  
5. Continue tentando até acertar! 🎯  
6. Após vencer, clique em **“Novo jogo”** para reiniciar.  

---

## 🧠 Lógica do Jogo

O JavaScript controla toda a dinâmica do jogo:
- Gera números aleatórios sem repetição até o limite (10).
- Compara o chute do jogador com o número secreto.
- Exibe mensagens personalizadas com o número de tentativas.
- Usa `responsiveVoice.speak()` para reproduzir as falas em voz alta.