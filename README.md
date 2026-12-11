# CryptoLab — Laboratório de Criptografia

Aplicação web interativa desenvolvida por **Kauã** para a **Situação de Aprendizagem 3 (Recuperação UC1 — Cybersegurança | SENAI 2026)**.

## Funcionalidades Implementadas
1. **Criptografia Simétrica (AES-256-GCM):** Geração de chave aleatória de 256 bits, cifragem com IV de 96 bits e validação de integridade na descriptografia.
2. **Criptografia Assimétrica (RSA-2048-OAEP + SHA-256):** Simulação entre Alice e Bob com geração de par de chaves (pública e privada) e bloqueio contra chaves privadas inválidas.
3. **Demonstração de Segurança (Ataque Eve):** Simulação de interceptação de rede, demonstrando que o acesso ao conteúdo criptografado não revela a mensagem original.
4. **Criptografia Híbrida (Envelope Digital):** Combinação de AES-GCM para cifrar os dados e RSA-OAEP para proteger a chave de sessão.
5. **Gráficos e Análise Comparativa (Anexo I):**
   - **Gráfico 1:** Comparação do tempo de execução de criptografia e descriptografia entre Simétrica e Assimétrica.
   - **Gráfico 2:** Variação do tempo de processamento conforme o tamanho da mensagem (50, 500 e 2.000 caracteres) com análise técnica.

## Como Executar
1. Mantenha os arquivos `index.html` e `style.css` na mesma pasta.
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (Google Chrome, Microsoft Edge, Mozilla Firefox ou Brave).

## Segurança
Nenhuma chave privada ou credencial real é armazenada no código-fonte; todas as chaves são geradas dinamicamente em memória pela **Web Crypto API** (`window.crypto.subtle`).
