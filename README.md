# Aplicação dos conhecimentos adquiridos sobre Ransoware; Keylogger

Projeto prático de estudo e gabarito desenvolvido em dupla para simular, documentar e analisar comportamentos de ransomware e captura de teclas em uma **máquina virtual (VM) isolada**, com foco em recuperação, detecção e defesa.

> **Aviso de escopo e ética:** Todo o experimento foi executado exclusivamente em VM com *snapshot* prévio, sobre arquivos fictícios e sem uso de credenciais reais ou exfiltração automática.

## Estrutura do Repositório

- `ransomware_simulado.py` — Cifragem/decifragem didática (`Fernet`) restrita a `C:\desafio_dio_ranso` e geração de nota simulada.
- `keylogger_lab.py` — Captura local de eventos com `pynput` em `logs.txt` (com filtro de teclas).
- `enviar_log.py` — Envio manual de log de auditoria via SMTP usando variáveis de ambiente.
- `prints/` — Capturas de tela das etapas executadas na VM.
- `README.md` — Documentação técnica e gabarito de revisão.

## Evidências e Capturas de Tela

### 1. Ransomware Simulado
- **Arquivos de teste e *snapshot*:** `senhas.txt` e `sigilo.txt` dentro de `C:\desafio_dio_ranso`.

- **Cifragem e nota de resgate simulada:** Execução da opção `1`, geração da chave fora da pasta alvo (evitando o `PermissionError` na raiz `C:\`) e criação do aviso fictício.
  
- **Restauração com a chave:** Execução da opção `2` carregando a chave salva e conferência da integridade do conteúdo original.
  ![Descriptografia e restauração](prints/03-ransomware- restauracao.png)

### 2. Keylogger Simulado (Escopo Local) e Envio Auditado
- **Captura em `.txt` e tratamento de filtro:** Registro em `logs.txt` e observação do comportamento de teclas especiais (como `[BACKSPACE]`).
 
- **Envio manual por e-mail:** Execução de `enviar_log.py` com `EMAIL_REMETENTE`, `EMAIL_SENHA_APP` e `EMAIL_DESTINATARIO`.


### 3. Reflexão sobre Defesa (Gabarito Resumido)

| Camada | Controle / Medida | O que mitiga no laboratório |
| :--- | :--- | :--- |
| **Endpoint** | Antivírus / EDR | Bloqueio de *hooks* globais, alertas de alteração em massa e quarentena. |
| **Rede** | Firewall / *Egress filtering* | Restrição de conexões SMTP/externas não autorizadas a partir de estações. |
| **Isolamento** | VM + *Snapshot* / Sandbox | Contenção de falhas de caminho ou efeitos colaterais sem atingir o host. |
| **Operação** | Backup offline + MFA | Restauração pós-ransomware e redução do impacto de credenciais expostas. |

## Lições Aprendidas e Erros Documentados
- **Permissão de escrita:** Salvar chaves diretamente em `C:\` pode gerar `PermissionError`; manter a chave em diretório do usuário/laboratório evita falhas e perda acidental.
- **Filtro de eventos:** Comparar objetos de tecla diretamente contra tuplas de *strings* não funciona; o filtro precisa inspecionar atributos como `name` ou `char`.
- **Limpeza pós-teste:** Remover logs/chaves temporários ou restaurar o *snapshot* da VM ao encerrar o estudo.
