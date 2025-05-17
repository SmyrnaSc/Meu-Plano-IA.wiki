## Meu Plano IA: Documentação do Código (Desenvolvido no Google Colab)

Este documento detalha o funcionamento do código do projeto "Meu Plano IA", com considerações sobre o ambiente de desenvolvimento utilizado: o Google Colaboratory (Colab).

**1. Estrutura de Arquivos:**

```
Meu-Plano-IA/
├── README.md
├── assets/
│   └── meu_plano_ia_logo.png
│   └── meu_plano_ia_logo_branca.png
│   └── meu_plano_ia_logo_branca_baner.png
└── meu-plano-ia.py      # Arquivo principal da aplicação Gradio e lógica do projeto
```

**2. Arquivo Principal: `meu-plano-ia.py` (Desenvolvimento em Google Colab):**

O arquivo `meu-plano-ia.py` contém toda a lógica principal do projeto e foi desenvolvido e testado principalmente no ambiente Google Colab. Isso implica algumas considerações sobre a execução e dependências:

  * **Importações:** Importa as bibliotecas `gradio`, `os`, `google.generativeai` e `json`. Essas bibliotecas são comumente disponíveis ou facilmente instaláveis no ambiente Colab.
  * **Chave da API do Gemini:** A chave da API do Google Gemini é obtida através da função `input()`. Ao rodar o código no Colab, será solicitado que você insira a sua chave na saída da célula de código. Para um uso mais robusto fora do Colab, considerar o uso de variáveis de ambiente seria recomendado.
  * **Funções Utilitárias:** Inclui as funções `parse_tempo_total()` para processar a duração do estudo e `parse_json_from_gemini()` para extrair dados JSON da resposta do Gemini. Essas funções são implementadas em Python padrão e funcionam sem dependências externas além das bibliotecas principais.
  * **Lógica dos Agentes (Integrada):** A lógica para o planejamento de módulos, detalhamento do conteúdo semanal e formatação do plano final está implementada diretamente dentro da função principal (`gerar_plano_estudos`) ou em funções auxiliares chamadas por ela. A natureza interativa do Colab facilitou o desenvolvimento e teste iterativo dessa lógica.
  * **Função `gerar_plano_estudos(...)`:**
      * Recebe as entradas do usuário da interface Gradio. Os campos de entrada do Gradio são renderizados diretamente na saída da célula do Colab.
      * Utiliza `parse_tempo_total()` para processar a duração do estudo.
      * Constrói prompts específicos para o modelo Gemini para cada etapa do processo. A facilidade de visualizar e ajustar prompts no Colab foi vantajosa durante o desenvolvimento.
      * Interage com o modelo Gemini (`model.generate_content(prompt)`). A saída das chamadas à API podia ser inspecionada diretamente nas células do Colab.
      * Utiliza `parse_json_from_gemini()` para extrair os dados estruturados das respostas do Gemini.
      * Formata o plano de estudos final em HTML para exibição na interface Gradio. O Colab renderiza a saída HTML diretamente, facilitando a visualização.
      * Utiliza a barra de progresso do Gradio, que é exibida interativamente na saída da célula do Colab.
  * **Definição da Interface Gradio (`with gr.Blocks() as demo:`):**
      * Define os componentes da interface web. Ao executar o código no Colab, a interface é renderizada diretamente na saída da célula, ou um link público temporário é fornecido quando `share=True` é utilizado.
  * **Bloco `if __name__ == "__main__":`:**
      * Solicita a chave da API do Gemini ao usuário através de `input()`.
      * Inicializa e lança a interface Gradio (`demo.launch(share=True)`). Ao usar `share=True` no Colab, um link público temporário é gerado, permitindo que a interface seja acessada fora do ambiente Colab.

**3. Ausência do `requirements.txt` (Considerações para Execução Fora do Colab):**

Embora o projeto tenha sido desenvolvido no Colab, para facilitar a execução em outros ambientes (localmente, por exemplo), é recomendável criar um arquivo `requirements.txt` na raiz do repositório com as dependências:

```
google-generativeai
gradio
```

Isso simplificará a instalação das bibliotecas necessárias em outros sistemas.

**4. Execução no Google Colab:**

Para executar este projeto no Google Colab:

1.  Faça o upload do arquivo `meu-plano-ia.py` e da pasta `assets` (com a logo) para o seu ambiente Colab. Se você criou um `requirements.txt` localmente, faça o upload dele também.
2.  Execute a célula de código contendo o conteúdo de `meu-plano-ia.py`.
3.  Quando solicitado, insira a sua chave da API do Google Gemini na saída da célula.
4.  A interface Gradio será renderizada na saída da célula (inline) ou um link público temporário será fornecido. Clique no link para interagir com o "Meu Plano IA".

**Conclusão sobre o Ambiente de Desenvolvimento:**

O Google Colab proporcionou um ambiente interativo e conveniente para o desenvolvimento e teste deste projeto, com fácil acesso às bibliotecas necessárias e visualização direta da interface Gradio. Para facilitar a execução fora do Colab, a inclusão de um `requirements.txt` é recomendada.