# Anatacos_analise_de_sentimentos_no_Azure

# 📝 Anotações Técnicas – Azure Speech Studio e Language Studio

## 1️⃣ Introdução
Este documento descreve, passo a passo, o processo de uso das ferramentas **Azure Speech Studio** e **Azure Language Studio** durante o desafio da DIO.  
O objetivo é registrar cada configuração, teste e insight obtido, servindo como guia para futuras implementações.

---

## 2️⃣ Preparação do Ambiente

### 2.1 Criar Conta no Azure
- Acesse: [https://azure.microsoft.com](https://azure.microsoft.com)
- Crie uma conta (se ainda não possuir).
- Ative o crédito gratuito inicial para testes.

### 2.2 Criar Recurso de Cognitive Services
- No portal do Azure, clique em **Criar recurso**.
- Pesquise por **Cognitive Services**.
- Preencha:
  - **Nome**: `meu-cognitive-service`
  - **Região**: escolha a mais próxima de você.
  - **Tipo de Preço**: Gratuito (F0), se disponível.
- Salve as **chaves** e a **URL do endpoint** para uso posterior.

---

## 3️⃣ Speech Studio – Reconhecimento e Síntese de Fala

### 3.1 Acessando o Speech Studio
- Vá para: [https://speech.microsoft.com](https://speech.microsoft.com)
- Selecione o recurso de Cognitive Services criado.

### 3.2 Teste de Conversão de Fala para Texto (Speech-to-Text)
1. Escolha **Conversão de fala para texto**.
2. Faça upload de um arquivo de áudio (`.wav` ou `.mp3`).
3. Configure:
   - Idioma de entrada (ex.: Português – Brasil)
   - Modelo: padrão
4. Execute o teste e analise a transcrição gerada.
5. Salve a transcrição para comparação.

### 3.3 Teste de Síntese de Texto para Fala (Text-to-Speech)
1. Escolha **Conversão de texto em fala**.
2. Digite um texto de exemplo.
3. Selecione voz, idioma e estilo (neutro, animado, formal, etc.).
4. Gere o áudio e salve o arquivo.

---

## 4️⃣ Language Studio – Processamento de Linguagem Natural

### 4.1 Acessando o Language Studio
- Vá para: [https://language.cognitive.azure.com](https://language.cognitive.azure.com)
- Selecione o mesmo recurso de Cognitive Services.

### 4.2 Análise de Sentimento
1. Crie um **novo projeto** de análise de texto.
2. Insira frases positivas, negativas e neutras.
3. Execute a análise e observe a pontuação (score) de cada sentimento.

### 4.3 Extração de Entidades (NER – Named Entity Recognition)
1. Escolha a funcionalidade **Extração de entidades**.
2. Insira textos com nomes, locais, datas e valores.
3. O sistema identificará automaticamente as entidades.

### 4.4 Classificação de Texto
1. Crie categorias personalizadas (ex.: Suporte, Comercial, Técnico).
2. Insira textos de exemplo para cada categoria.
3. Treine o modelo e teste novas entradas.

---

## 5️⃣ Integração de Voz e Linguagem
- Combine a transcrição gerada pelo **Speech Studio** com a análise de sentimentos e extração de entidades no **Language Studio**.
- Caso de uso exemplo:
  - Um cliente liga para o suporte.
  - O áudio é convertido para texto.
  - O texto é analisado para detectar sentimentos e identificar palavras-chave.

---

## 6️⃣ Insights e Observações
- **Qualidade do Áudio**: Quanto melhor a qualidade e menor o ruído, mais precisa a transcrição.
- **Idioma e Sotaque**: A escolha correta aumenta a precisão.
- **Escalabilidade**: Ambas as ferramentas podem ser integradas em sistemas reais via APIs do Azure.
- **Casos de Uso**:
  - Atendimento ao cliente automatizado
  - Geração de legendas em tempo real
  - Monitoramento de redes sociais
  - Acessibilidade para deficientes auditivos

---

## 7️⃣ Próximos Passos
- Explorar **tradução de fala em tempo real** no Speech Studio.
- Criar um chatbot integrado com análise de sentimentos.
- Testar a integração com **Power Automate** e **Microsoft Teams**.

---

📅 **Data:** Agosto/2025  
✍️ **Autor:** David Tomás
