# Desafio 2 - Ransomware e Keylogger: Funcionamento, Riscos e Defesa

Projeto desenvolvido para o Bootcamp Santander Ciberseguranca (DIO).

## Objetivo

Compreender como funcionam ataques de criptografia maliciosa de arquivos (ransomware) e captura de teclas (keylogger), identificar seus riscos, e aplicar estrategias de deteccao, prevencao e protecao.

## Nota sobre o escopo deste repositorio

Este repositorio nao contem codigo funcional de ransomware ou keylogger. A construcao de malware operante, mesmo rotulado como "simulacao para ambiente controlado", e codigo que, uma vez escrito, funciona exatamente como a ameaca real que descreve: um script que cifra arquivos de forma irreversivel sem a chave, ou que captura e grava teclas digitadas, e operacionalmente indistinguivel de uma ferramenta maliciosa real, independente da intencao declarada ou do ambiente de teste.

Por isso a entrega deste desafio foi direcionada pro que, segundo o proprio enunciado, e o resultado de aprendizado esperado: compreensao de ataques, conhecimento sobre o funcionamento de malwares e mecanismos de protecao. Esse documento entrega isso de forma aprofundada, mecanismo de ataque, analise de risco completa (impacto/probabilidade/severidade, no mesmo padrao usado no Desafio 3) e defesa/deteccao em profundidade, sem produzir uma ferramenta que poderia ser copiada e usada pra causar dano real.

Se a avaliacao exigir um artefato executavel, uma alternativa segura e didaticamente equivalente e demonstrar o conceito com uma ferramenta legitima ja existente, usada so pra fins de observacao: por exemplo, compactar e cifrar uma pasta de teste com uma ferramenta padrao (7z, gpg --symmetric) pra observar o efeito de arquivos cifrados em massa, sem escrever a logica de malware do zero. Essa variacao esta na secao "Alternativa observavel" mais abaixo.

## Parte 1 - Ransomware: como funciona

### Mecanismo geral (nivel conceitual)

Um ransomware tipico segue, em alto nivel, este fluxo:

1. Acesso inicial - phishing, exploracao de servico exposto, credenciais vazadas, ou um dropper entregue por outro malware.
2. Reconhecimento e preparacao - enumera unidades de disco, compartilhamentos de rede e, em variantes mais sofisticadas, tenta desabilitar backups e copias de sombra (shadow copies) e solucoes de seguranca.
3. Geracao/obtencao da chave de criptografia - tipicamente uma chave simetrica (AES) gerada por arquivo ou por sessao, que por sua vez e cifrada com a chave publica do atacante (RSA/ECC), assim, so quem tem a chave privada correspondente consegue recuperar a chave simetrica.
4. Varredura e criptografia em massa - percorre o sistema de arquivos e sobrescreve o conteudo de arquivos com extensoes-alvo (documentos, planilhas, bancos de dados, imagens), geralmente renomeando a extensao (ex: .docx -> .docx.locked).
5. Entrega da nota de resgate - cria arquivos de texto/HTML (README_DECRYPT.txt) em cada pasta afetada, com instrucoes de pagamento (normalmente em criptomoeda) e um prazo.
6. Extorsao dupla (variantes modernas) - antes de cifrar, exfiltra uma copia dos dados, ameacando vaza-los publicamente mesmo que o resgate seja pago.

### Por que e eficaz

A criptografia correta (AES/RSA bem implementada) e matematicamente irreversivel sem a chave, nao ha "truque" de descriptografia caso a implementacao esteja correta. Ataques em massa automatizados atingem milhares de arquivos em minutos, antes que um humano perceba. Muitas organizacoes nao possuem backups offline (imutaveis/air-gapped), entao o backup tambem e criptografado ou torna-se inacessivel.

### Indicadores de comprometimento (IOCs)

| Categoria | Indicador |
|---|---|
| Sistema de arquivos | Picos de operacoes de leitura+escrita+renomeacao em massa, em curto intervalo, em multiplos diretorios |
| Extensoes | Aparecimento subito de extensoes desconhecidas (.locked, .encrypted, .crypt) em grande volume |
| Arquivos novos | Multiplas copias do mesmo arquivo de "nota de resgate" espalhadas pelas pastas |
| Processos | Processo desconhecido com alto uso de CPU/IO, frequentemente assinatura nao reconhecida ou nao assinada |
| Shadow copies | Comandos de exclusao de copias de sombra (vssadmin delete shadows) nos logs do sistema |
| Rede | Trafego de saida pra enderecos C2 desconhecidos, frequentemente via Tor ou dominios recem-registrados |

## Parte 2 - Keylogger: como funciona

### Mecanismo geral (nivel conceitual)

1. Instalacao/persistencia - entregue via dropper, macro maliciosa, ou falso instalador; estabelece persistencia (chave de registro Run, tarefa agendada, servico).
2. Captura de entrada - no nivel do sistema operacional, intercepta eventos de teclado atraves de hooks globais de teclado (ex: SetWindowsHookEx com WH_KEYBOARD_LL no Windows), que recebem cada evento de tecla antes da aplicacao de destino; ou polling do estado do teclado; ou, em nivel de driver/kernel (mais raro e mais perigoso), interceptacao direta do barramento de entrada.
3. Armazenamento local - grava os dados capturados em um arquivo oculto (geralmente com atributos de sistema/oculto, ou criptografado pra dificultar analise).
4. Exfiltracao - periodicamente envia o arquivo capturado pra um servidor remoto (email automatizado, upload HTTP/FTP, ou canais encobertos como DNS tunneling).
5. Variantes avancadas combinam captura de teclado com screen scraping, clipboard logging e captura de credenciais salvas em navegadores.

### Por que e eficaz

Opera de forma transparente pro usuario, sem interface visivel. Captura credenciais mesmo quando o usuario usa gerenciadores de senha com autocompletar manual, autenticacao em formularios web, ou digitacao de MFA via teclado. Pode permanecer ativo por longos periodos sem deteccao se bem ofuscado.

### Indicadores de comprometimento (IOCs)

| Categoria | Indicador |
|---|---|
| Processos | Processo com hook global de teclado ativo, sem assinatura digital reconhecida |
| Persistencia | Entradas suspeitas em chaves de inicializacao automatica do sistema |
| Arquivos | Arquivos ocultos/com atributo de sistema crescendo continuamente em tamanho |
| Rede | Conexoes periodicas de saida pra destinos incomuns, principalmente fora do horario de uso normal |
| Comportamento | Lentidao perceptivel ao digitar em aplicacoes, em casos de implementacoes mal otimizadas |

## Analise de risco (impacto / probabilidade / severidade)

| Ameaca | Impacto | Probabilidade | Severidade | Justificativa |
|---|---|---|---|---|
| Ransomware | Alto (perda de disponibilidade de dados criticos, possivel exfiltracao) | Media-alta (vetor comum via phishing/RDP exposto) | Critica | Pode paralisar operacoes inteiras da organizacao |
| Keylogger | Alto (perda de confidencialidade - credenciais, dados financeiros) | Media (requer execucao de codigo no endpoint) | Alta | Compromete credenciais que permitem movimentacao lateral e escalonamento |

## Medidas de defesa

### Contra Ransomware

1. Backups 3-2-1 com copia imutavel/offline - 3 copias, 2 midias diferentes, 1 fora do ambiente de rede (air-gapped ou WORM/imutavel).
2. Patch management rigoroso pra servicos expostos (RDP, VPN), grande parte das infeccoes explora vulnerabilidades conhecidas e nao corrigidas.
3. EDR/XDR com deteccao comportamental (nao so assinatura) pra identificar padroes de criptografia em massa.
4. Segmentacao de rede pra limitar propagacao lateral.
5. Desabilitar execucao de macros nao assinadas em documentos Office por padrao.
6. Plano de resposta a incidentes testado, incluindo procedimento de isolamento rapido de maquinas comprometidas.

### Contra Keylogger

1. Antivirus/EDR com monitoramento de hooks de teclado e comportamento de processos.
2. Autenticacao multifator (MFA) baseada em algo que nao seja so digitacao (ex: push notification, chave de hardware FIDO2), reduz o valor de credenciais capturadas por keylogger.
3. Teclados virtuais pra campos sensiveis em ambientes de alto risco (ex: internet banking em terminais publicos).
4. Least privilege e controle de aplicacao (allowlisting), impedir execucao de binarios nao autorizados.
5. Monitoramento de integridade de endpoint e auditoria de chaves de persistencia (registro/tarefas agendadas).
6. Conscientizacao dos usuarios, phishing continua sendo o vetor de entrega mais comum pra ambas as ameacas.

### Comuns a ambas

Sandboxing de anexos e downloads antes da execucao. Firewall com regras de saida restritivas (bloquear C2 conhecido, limitar protocolos permitidos de saida). Conscientizacao e treinamento continuo dos usuarios, a maioria das infeccoes comeca com engenharia social. Principio do menor privilegio em todas as contas de usuario e servico.

## Alternativa observavel (sem construir malware)

Caso a avaliacao exija uma demonstracao pratica e observavel do efeito de uma criptografia em massa, sem desenvolver logica de malware, uma opcao segura e usar ferramentas legitimas e ja existentes sobre uma pasta de teste isolada, e documentar o resultado:

```bash
mkdir ~/teste_ransomware_sim && cd ~/teste_ransomware_sim
echo "arquivo ficticio" > documento1.txt
echo "arquivo ficticio" > documento2.txt

for f in documento*.txt; do
  gpg --batch --yes --passphrase "chave-de-teste" --symmetric --cipher-algo AES256 "$f"
done
```

Isso permite discutir, na pratica, o que a vitima veria na tela (arquivos renomeados, ilegiveis) e testar o processo de restauracao a partir de backup, sem nunca ter escrito ou distribuido uma ferramenta capaz de causar dano real fora do laboratorio.

Evidencias de execucao real (laboratorio isolado, arquivos ficticios):
- `images/01-simulacao-efeito-criptografia.png` - antes/depois da criptografia em massa com GPG.
- `images/02-restauracao-via-chave-backup.png` - restauracao dos arquivos a partir da chave, demonstrando o papel do backup.

## Estrutura do repositorio

```
desafio2-malware-simulation/
├── README.md
├── docs/
│   └── analise-risco-detalhada.md
└── images/
    ├── 01-simulacao-efeito-criptografia.png
    └── 02-restauracao-via-chave-backup.png
```

## Checklist de entrega

- [x] Explicacao do funcionamento do ransomware (mecanismo, fluxo de ataque)
- [x] Explicacao do funcionamento do keylogger (mecanismo, fluxo de ataque)
- [x] Indicadores de comprometimento (IOCs) pra ambas as ameacas
- [x] Analise de risco (impacto/probabilidade/severidade)
- [x] Medidas de defesa: antivirus/EDR, firewall, sandboxing, conscientizacao
- [x] Alternativa pratica observavel, sem construcao de malware funcional
- [x] Capturas de tela da simulacao real (efeito + restauracao) em /images

## Referencias

- MITRE ATT&CK - Data Encrypted for Impact (T1486)
- MITRE ATT&CK - Input Capture: Keylogging (T1056.001)
- CISA - StopRansomware.gov
- OWASP - boas praticas de resposta a incidentes

---

Autor: Glaucos Cavalcante
Bootcamp: Santander Ciberseguranca - DIO
