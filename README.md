Simulação Educacional de Ransomware em Python (AES-CTR)

Aviso Ético e de Segurança: Projeto desenvolvido exclusivamente para fins educacionais e de análise defensiva em ambiente isolado de laboratório. Não execute este código em sistemas de produção ou sobre arquivos reais sem backup.

Objetivo do Desafio

Projeto prático desenvolvido no âmbito de desafio da DIO para compreender o funcionamento técnico da criptografia simétrica aplicada à retenção/alteração de arquivos, o fluxo de reversão controlada e as medidas defensivas contra ataques de ransomware.

Estrutura do Projeto

.
├── encrypter.py      # Lê o arquivo alvo, criptografa em AES-CTR e remove o original
├── decrypter.py      # Lê o arquivo criptografado, reverte via AES-CTR e restaura o original
├── requirements.txt  # Dependência Python utilizada (pyaes)
└── README.md         # Documentação técnica e guia de execução


Funcionamento Técnico

Criptografia (encrypter.py):

Impede a alteração acidental dos próprios arquivos do repositório (PROTECTED_FILES).

Lê o arquivo alvo em modo binário e aplica o algoritmo AES no modo CTR (pyaes.AESModeOfOperationCTR) com chave de 16 bytes (AES-128).

Grava o conteúdo cifrado com o sufixo .ransomwaretroll e remove o arquivo original.

Descriptografia (decrypter.py):

Valida a existência do arquivo com sufixo .ransomwaretroll.

Aplica aes.decrypt() utilizando a mesma chave de 16 bytes para recuperar os bytes originais.

Recria o arquivo original e remove o arquivo cifrado.

Limitações e Observações de Criptografia

Em cenários reais, reutilizar uma chave estática ou um mesmo fluxo/contador no modo CTR sem gerenciamento adequado de nonce/IV e derivação segura de chaves compromete a segurança criptográfica.

O foco aqui é didático: observar o ciclo de leitura binária, transformação criptográfica, substituição de artefatos e recuperação.

Como Executar em Laboratório

# 1. Crie e ative um ambiente virtual
python -m venv .venv
source .venv/bin/activate  # No Windows (PowerShell): .venv\Scripts\Activate.ps1

# 2. Instale a dependência
pip install -r requirements.txt

# 3. Crie um arquivo descartável para o teste
echo "alo brasil" > teste.txt

# 4. Execute a criptografia
python encrypter.py teste.txt

# 5. Execute a descriptografia para restaurar o arquivo
python decrypter.py teste.txt.ransomwaretroll


Defesa e Mitigação (Visão Blue Team)

Backups offline e imutáveis: manter cópias isoladas e testadas periodicamente (regra 3-2-1 com imutabilidade) é a principal garantia de recuperação.

Princípio do menor privilégio: limitar permissões de escrita em diretórios críticos e compartilhamentos de rede.

Monitoramento e detecção: acompanhar picos de renomeação em massa, criação de extensões anômalas e execução suspeita de scripts.

Resposta a incidentes: isolar o host da rede imediatamente ao detectar comportamento anômalo, preservar evidências e seguir o plano de contenção e recuperação.
