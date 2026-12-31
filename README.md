# Item Script para Tormenta 20

**Se o item pode ser usado, ele também pode fazer muito mais!**

Já imaginou criar uma Engenhoca que aumenta sua CD a cada utilização? Um item que controla suas próprias cargas? Uma habilidade que executa uma automação específica sempre que é ativada?

O **Item Script para Tormenta 20** permite adicionar scripts personalizados diretamente aos itens do Foundry VTT.

Com ele, você pode criar automações que são executadas automaticamente quando um item é utilizado, sem precisar criar uma macro separada para cada situação.

O módulo disponibiliza um editor de scripts na própria ficha dos itens e permite acessar informações do personagem, do item utilizado e da rolagem realizada.

---

## ✨ O que o módulo oferece?

- **Scripts por item:** cada item pode ter seu próprio código JavaScript.
- **Execução automática:** o script é executado quando o item é utilizado.
- **Acesso ao personagem:** consulte e manipule informações do ator que utilizou o item.
- **Acesso ao item:** utilize propriedades como nome, círculo da magia e flags personalizadas.
- **Acesso à rolagem:** receba o resultado da primeira rolagem associada à utilização do item.
- **Integração com o Foundry:** utilize recursos como chat, cena, interface e documentos.
- **Editor integrado:** crie e edite scripts diretamente na ficha do item.
- **Compêndio de exemplo:** inclui scripts para Engenhocas que podem servir como ponto de partida para suas próprias automações.

## 📝 Como utilizar

É muito simples adicionar um script a um item.

1. Abra a ficha de qualquer item no mundo.
2. Clique no botão **Script**, localizado no cabeçalho da janela.
3. Escreva ou cole seu código JavaScript no editor.
4. Clique em **Salvar**.
5. Utilize o item normalmente!

A partir daí, sempre que o item for utilizado e sua rolagem for identificada, o script associado será executado.

O código fica armazenado nas flags do próprio item, permitindo que cada item tenha sua automação independente.

---

## 🧙 O que é possível fazer?

As possibilidades dependem do que você implementar no script. Alguns exemplos:

### Engenhocas com CD variável

Crie uma Engenhoca cuja CD aumenta a cada utilização, armazenando o valor diretamente no item.

Isso permite controlar uma progressão própria sem precisar manter anotações externas.

### Controle de cargas e utilizações

Utilize flags para armazenar quantas cargas restam em um item, controlar utilizações ou aplicar regras específicas.

### Automações personalizadas

- Enviar mensagens adicionais ao chat.
- Consultar informações do personagem.
- Alterar recursos do ator.
- Registrar informações no próprio item.
- Integrar o item com outros módulos.
- Aplicar efeitos e executar regras específicas da campanha.

---

## 💡 Exemplo: Engenhoca com CD crescente

O módulo inclui um exemplo de script que controla a CD de ativação de uma Engenhoca.

A cada utilização, o script consulta a CD armazenada no item, inicializa o valor caso ainda não exista e acrescenta 5 pontos.

```javascript
const ENGENHOCA = item.name;
const CIRCULO = Number(item.system?.circulo) || 1;
const CIRCULO_BONUS = [0, 1, 3, 6, 10, 15][CIRCULO] || 1;

let valor = await item.getFlag("item-script-t20", "cd");

if (typeof valor !== "number") {
  valor = 15 + CIRCULO_BONUS;
}

valor += 5;

await item.setFlag("item-script-t20", "cd", valor);

ChatMessage.create({
  content: `<b>CD atual de ${ENGENHOCA}:</b> ${valor - 5} (Círculo: ${CIRCULO})`,
  speaker: ChatMessage.getSpeaker()
});
```

Esse exemplo demonstra como utilizar informações do item, armazenar valores persistentes e publicar mensagens no chat.

O script pode ser adaptado para considerar outros fatores, como PM adicionais gastos em aprimoramentos.

---

## 🧰 Compêndio de scripts para Engenhocas

O módulo inclui o compêndio **Script para Engenhocas**, disponibilizado para servir como referência e ponto de partida para automações.

Você pode consultar suas macros, copiá-las e adaptá-las às necessidades da sua campanha.

É uma maneira prática de aprender como utilizar o Item Script e desenvolver suas próprias soluções.

---

## 🧑‍💻 Contexto disponível nos scripts

O código executado recebe algumas referências importantes:

| Variável | Conteúdo |
|---|---|
| `actor` | Personagem que utilizou o item. |
| `item` | Item que está sendo utilizado. |
| `token` | Primeiro token ativo do personagem, quando disponível. |
| `speaker` | Identificação do personagem e token para mensagens no chat. |
| `ChatMessage` | Classe utilizada para criar mensagens no chat. |
| `canvas` | Acesso à cena e ao canvas do Foundry. |
| `game` | Acesso aos dados e serviços do mundo. |
| `ui` | Acesso à interface e notificações do Foundry. |
| `roll` | Primeira rolagem identificada na mensagem de utilização do item. |

Os scripts também podem utilizar métodos do próprio item, como `getFlag()` e `setFlag()`, para armazenar informações personalizadas.

Isso permite criar comportamentos que persistem entre utilizações do item.

---

## ⚠️ Cuidados ao escrever scripts

O Item Script executa código JavaScript com acesso a recursos do Foundry. Portanto:

- Utilize somente scripts de fontes confiáveis.
- Revise o código antes de adicioná-lo a itens compartilhados.
- Um script com erros pode interromper sua própria execução.
- Alterações em atores, itens e outros documentos podem afetar permanentemente os dados da campanha.
- Faça backup do mundo antes de testar automações que alterem dados importantes.

**Importante:** o módulo não valida se o código está de acordo com as regras de Tormenta20. A lógica e os efeitos implementados são responsabilidade de quem escreveu o script.

---

## 📦 Instalação

### Dependência obrigatória: libWrapper

O módulo utiliza o **libWrapper** para interceptar a utilização dos itens.

Essa dependência é obrigatória. Sem ela, o módulo não conseguirá registrar a execução dos scripts.

Se ainda não tiver o libWrapper instalado:

1. Abra o Foundry VTT.
2. Acesse **Configurar e Instalar → Módulos de Complemento → Instalar Módulo**.
3. Cole o endereço abaixo no campo **URL do Manifesto**:

   `https://github.com/ruipin/fvtt-lib-wrapper/releases/latest/download/module.json`

4. Clique em **Instalar**.
5. Ative o libWrapper no mundo.

### Instalação pelo Foundry VTT

1. Abra o Foundry VTT.
2. Acesse **Configurar e Instalar → Módulos de Complemento → Instalar Módulo**.
3. Cole o endereço abaixo no campo **URL do Manifesto**:

   `https://raw.githubusercontent.com/keitan-lend/item-script-para-tormenta-20/main/module.json`

4. Clique em **Instalar**.
5. Entre no mundo de Tormenta20.
6. Acesse **Configurar Partida → Gerenciar Módulos**.
7. Ative o **Item Script para Tormenta 20**.

### Instalação manual

1. Acesse a página de [Releases](https://github.com/keitan-lend/item-script-para-tormenta-20/releases).
2. Baixe o arquivo `item-script-t20.zip` da versão desejada.
3. Extraia o conteúdo na pasta `Data/modules/item-script-t20`.
4. Confirme que o arquivo `module.json` está diretamente dentro dessa pasta.
5. Certifique-se de que o libWrapper está instalado e ativo.
6. Reinicie o Foundry VTT.
7. Ative o módulo nas configurações do mundo.

---

## ℹ️ Compatibilidade

- **Foundry VTT:** versão 13 ou superior.
- **Versão verificada:** Foundry VTT 14.
- **Sistema:** Tormenta20.
- **Dependência obrigatória:** libWrapper 1.13.0 ou superior.
- **Idioma:** Português (Brasil).

---

## 🧩 Sobre o projeto

Este projeto é um fork e uma adaptação do trabalho original de [Haydgi](https://github.com/Haydgi/item-script-para-tormenta-20).

As modificações desta versão incluem a adaptação para o Foundry VTT v14 e o sistema Tormenta20, além da continuidade do desenvolvimento e manutenção.

**Desenvolvimento e manutenção:** [keitan-lend](https://github.com/keitan-lend)

**Repositório:** https://github.com/keitan-lend/item-script-para-tormenta-20

**Projeto original:** https://github.com/Haydgi/item-script-para-tormenta-20

---

**Dê vida às suas ideias. Faça cada item ter suas próprias regras!**