Crachá Moderno Digital

Um template simples, elegante e moderno para um crachá de identificação digital, construído inteiramente com HTML e CSS puro. Ideal para ser usado como card de perfil, identificação de funcionários em painéis internos ou como exercício prático de estilização com CSS.

Principais Funcionalidades
Design Moderno: Utiliza sombras (box-shadow), bordas arredondadas e um fundo em gradiente para destacar o cartão no centro da tela.

Foto de Perfil Circular: A imagem do funcionário é automaticamente ajustada e cortada em formato circular usando border-radius e object-fit: cover.

Layout Centralizado: O uso de CSS Flexbox no body garante que o crachá fique perfeitamente centralizado em qualquer tamanho de tela.

Fácil de Customizar: Código limpo e sem frameworks, facilitando a alteração de cores, textos e imagens.

Tecnologias Utilizadas
HTML5: Estruturação semântica do cartão (foto, nome, cargo e QR Code).

CSS3: Estilização visual, incluindo Flexbox, gradientes e formatação de imagens.

Como Usar e Customizar
Siga os passos abaixo para rodar e personalizar o crachá com as suas informações:

1. Estrutura de Arquivos
Certifique-se de ter os seguintes arquivos na mesma pasta:

index.html (contendo a estrutura em HTML).

style.css (contendo o código CSS).

As imagens que você vai utilizar.

2. Alterando as informações pessoais
Abra o arquivo index.html e edite as seguintes linhas dentro da div com a classe cracha:

Nome: Coloque o nome desejado.

Cargo: Altere para a profissão desejada.

ID: Mude 00123 para o número de identificação desejado.

3. Substituindo as Imagens
Para que o crachá funcione corretamente, você precisa ter suas próprias imagens na pasta do projeto e atualizar o caminho (atributo src) no arquivo HTML:

Logo da Empresa: ```html img src="sua-logo-aqui.webp" alt="Logo da Empresa" class="logo"

Foto de Perfil: ```html img src="sua-foto-aqui.jpg" alt="Foto do Funcionário" class="foto"

QR Code: ```html img src="seu-qr-code-aqui.png" alt="QR Code"

4. Alterando as Cores (Opcional)
Se desejar mudar a cor principal do crachá (atualmente azul #007bff), abra o arquivo style.css e substitua esse código hexadecimal nas seguintes propriedades:

No background do body (para mudar o gradiente do fundo).

No border-top da classe .cracha (a linha colorida no topo do cartão).

No border da classe .foto (a borda ao redor da foto de perfil).
