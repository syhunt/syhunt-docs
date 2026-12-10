# Modos de engine

## Visão geral

Syhunt 7.3 representa um marco importante na evolução do produto. É a primeira versão a introduzir engines de análise baseadas em IA executadas localmente, em conjunto com a engine determinística clássica, oferecendo novos modos de análise: Symbiotic AI, Deep AI Audit, Pure AI e Augmented. Juntas, essas inovações definem a próxima geração do Syhunt Hybrid: Syhunt Hybrid NX.

Cada modo de engine ativa uma combinação específica de engines de análise, oferecendo diferentes níveis de profundidade de análise, requisitos computacionais e detecção de vulnerabilidades assistida por IA.

Toda análise baseada em IA é realizada localmente, no próprio dispositivo, sem necessidade de serviços externos de IA ou transmissão do código-fonte da aplicação a provedores de IA de terceiros.

Embora o modo Deterministic clássico continue disponível para os usuários atuais, os novos modos baseados em IA são exclusivos do Syhunt Hybrid NX e exigem uma migração de licença paga para os atuais titulares de licenças. Isso reflete o volume extraordinário de pesquisa, engenharia, treinamento e otimização de modelos, recursos computacionais e tempo de desenvolvimento investidos na criação desses recursos, bem como o investimento contínuo necessário para aprimorá-los e expandi-los em versões futuras. Consulte [Licenciamento e disponibilidade](#licenciamento-e-disponibilidade) para mais detalhes.

### IA responsável e disponibilidade da edição Community

No passado, a Syhunt oferecia o Syhunt Community, uma edição com recursos limitados de seu software de testes de segurança de aplicações. Atualmente, a Syhunt avalia a possibilidade de lançar uma nova edição Community baseada em sua tecnologia NX de próxima geração.

Entretanto, uma consideração fundamental nesse processo é o desenvolvimento e a distribuição responsáveis de tecnologias de segurança baseadas em IA. A capacidade do Syhunt Hybrid NX de descobrir vulnerabilidades em código-fonte de aplicações em larga escala usando inteligência artificial gera preocupações significativas quanto ao seu potencial uso indevido, especialmente porque nossos modelos de IA foram especificamente treinados e altamente otimizados para a descoberta de vulnerabilidades e projetados para execução integralmente local com GPUs de consumo amplamente disponíveis.

Por esse motivo, o acesso ao Syhunt Hybrid NX está atualmente restrito a empresas e órgãos governamentais, sujeito a uma análise prévia de antecedentes e a um processo de aprovação da organização.

A Syhunt continua comprometida em apoiar a comunidade de cibersegurança em geral, garantindo que seus recursos avançados de descoberta de vulnerabilidades por IA sejam disponibilizados de forma responsável. A eventual introdução de uma edição Community baseada em NX dependerá do resultado dessa avaliação em andamento.

## Comparação dos modos de engine

A tabela a seguir apresenta as engines de análise ativadas por cada modo durante os testes estáticos de segurança de aplicações (SAST).

| Engine de análise | Symbiotic AI | Deep AI Audit | Pure AI | Augmented | Deterministic |
|---|---|---|---|---|---|
| Engine determinística (baseada em regras) | Sim | Sim | — | Sim | Sim |
| Engine Symbiotic AI | Completo | Completo | Completo | Apenas pontuação de confiança | — |
| Engine Deep AI Audit (Sastria) | — | Sim | Sim | — | — |
| Engine Deep AI Audit (SastriaTwin) | — | Sim | Sim | — | — |
| Engine Secrets AI | Completo | Completo | Completo | Apenas redução de falsos positivos | — |
| Engine Jet AI (planejada) | Planejado | Planejado | Planejado | Planejado | — |
| **Engines ativas** | **3** | **5** | **4** | **3** | **1** |
| **Quantidade planejada de engines (incluindo JET-AI)** | **4** | **6** | **5** | **4** | **1** |
| **GPU obrigatória** | **Não** | **Sim** | **Sim** | **Não** | **Não** |
| **Identificador CLI** | `symb` | `deep` | `pure` | `aug` | `det` |

FP Reduction significa redução de falsos positivos. O JET-AI está em desenvolvimento, com integração completa prevista para o início de 2027. O JET-AI ainda não foi integrado ao Syhunt; sua inclusão na tabela reflete a composição planejada das engines. Um travessão indica que a engine não é ativada no modo selecionado.

## Compatibilidade dos scanners

A disponibilidade dos modos de engine depende do tipo de análise de segurança realizada. A análise estática (SAST) e a análise mobile (MAST) oferecem suporte aos cinco modos, a análise dinâmica (DAST) oferece suporte a três e a análise de APIs (AAST) oferece suporte a dois.

| Modo de engine | Análise estática (SAST) | Análise mobile (MAST) | Análise dinâmica (DAST) | Análise de APIs (AAST) | GPU obrigatória |
|---|---|---|---|---|---|
| Symbiotic AI | Sim | Sim | Sim | Não | Não |
| Deep AI Audit | Sim | Sim | Não | Não | Sim |
| Pure AI | Sim | Sim | Não | Não | Sim |
| Augmented | Sim | Sim | Sim | Sim | Não |
| Deterministic | Sim | Sim | Sim | Sim | Não |

Deep AI Audit e Pure AI são atualmente exclusivos das análises estática e mobile. Todos os modos disponíveis para análise dinâmica e de APIs podem operar sem exigir uma GPU.

## Engines de análise e cobertura

O Syhunt Hybrid NX integra várias tecnologias de análise, cada uma com sua própria cobertura de vulnerabilidades, suporte a linguagens de programação, cobertura de frameworks e requisitos computacionais. Os números de cobertura abaixo referem-se à análise de código-fonte.

### Engine determinística

A engine de análise clássica da Syhunt, baseada em regras, desenvolvida e continuamente aprimorada ao longo de sucessivas gerações do produto.

- 49 categorias de vulnerabilidades.
- Suporte limitado à detecção de segredos.
- 18 linguagens de programação.
- 29 frameworks.
- Não requer GPU.

A engine determinística fornece a base da análise de segurança tradicional e permanece disponível independentemente das novas engines baseadas em IA.

### Engine Symbiotic AI

A engine Symbiotic AI da Syhunt integra análise determinística e inteligência artificial em um sistema de análise unificado.

A versão inicial concentra-se em cinco categorias principais de vulnerabilidades:

- Cross-Site Scripting (XSS), incluindo XSS baseado no DOM.
- Injeção de SQL.
- Injeção de comandos.
- Inclusão remota de arquivos (RFI) e inclusão local de arquivos (LFI).
- Exposição de segredos.

Inicialmente, a engine concentra-se em PHP, JavaScript, Python e Java, oferecendo também recursos de análise independentes de linguagem. Está previsto suporte especializado a 20 linguagens de programação, além da expansão da cobertura de vulnerabilidades.

A engine cobre mais de 60 frameworks e pode operar em CPUs convencionais sem exigir GPU. A aceleração por GPU pode melhorar ainda mais seu desempenho.

#### Análise independente de linguagem

Além do suporte especializado a linguagens de programação, a engine Symbiotic AI oferece recursos de análise independentes de linguagem, permitindo identificar possíveis vulnerabilidades de segurança em código-fonte escrito em outras linguagens de programação.

Por padrão, a análise independente de linguagem opera de forma mais restrita em todos os métodos de análise (hunt methods), para minimizar falsos positivos e manter a qualidade e a confiabilidade dos resultados.

O método de análise **Complete Paranoid** é uma exceção, habilitando o modo experimental completo de análise independente de linguagem da engine Symbiotic AI. Isso permite uma análise de segurança mais abrangente do código-fonte, independentemente da linguagem de programação utilizada.

Quando combinado com um modo de engine que ativa todos os recursos da engine Symbiotic AI, o método Complete Paranoid pode, portanto, ser usado para analisar aplicações escritas em linguagens de programação ainda não oficialmente suportadas pela Syhunt.

Como esse recurso é experimental, a precisão da detecção de vulnerabilidades pode variar e a análise pode gerar um número maior de falsos positivos, especialmente ao analisar código-fonte escrito em linguagens de programação não suportadas.

### Engines Sastria AI

As engines Sastria AI, incluindo Sastria e SastriaTwin, utilizam modelos avançados de raciocínio por IA, executados localmente e especializados em análise de segurança de aplicações. Essas engines fornecem os recursos de análise aprofundada disponíveis nos modos Deep AI Audit e Pure AI.

Sua cobertura inclui:

- OWASP Top 10.
- OWASP API Security Top 10.
- OWASP Mobile Top 10.
- 42 categorias de vulnerabilidades, incluindo segredos.
- Especialização em 20 linguagens de programação, além de recursos de análise independentes de linguagem.
- Mais de 50 frameworks.

É necessário hardware de GPU compatível para ativar essas engines.

#### Arquitetura de análise paralela

As engines Sastria AI operam em paralelo com o outro fluxo de análise, sem aguardar sua conclusão.

No modo Deep AI Audit, as engines Sastria AI são executadas simultaneamente ao fluxo combinado de análise das engines determinística, Symbiotic AI e Secrets AI. A engine determinística e a engine Symbiotic AI não constituem fluxos paralelos separados. A engine Secrets AI opera em conjunto com a engine Symbiotic AI.

No modo Pure AI, as engines Sastria AI são executadas simultaneamente ao fluxo combinado de análise das engines Symbiotic AI e Secrets AI, sem ativar a engine determinística independente.

Essa arquitetura permite que o raciocínio independente por IA ocorra em conjunto com as demais tecnologias de análise, sem introduzir uma dependência sequencial entre os dois fluxos.

**Deep AI Audit — arquitetura simplificada:**

```mermaid
flowchart TD
    A[Código-fonte] --> B[Fluxo Deterministic, Symbiotic AI e Secrets AI]
    A --> C[Engines Sastria AI]
    B --> D[Resultados da análise de segurança]
    C --> D
```

**Pure AI — arquitetura simplificada:**

```mermaid
flowchart TD
    A[Código-fonte] --> B[Fluxo Symbiotic AI e Secrets AI]
    A --> C[Engines Sastria AI]
    B --> D[Resultados da análise de segurança]
    C --> D
```

Os diagramas mostram o Secrets AI como parte do fluxo Symbiotic AI e não especificam a ordem interna de execução do fluxo combinado. O JET-AI não é apresentado porque ainda não foi integrado.

#### Análise independente de linguagem

Diferentemente da engine Symbiotic AI, as engines Sastria AI operam com todos os seus recursos de análise em todos os métodos de análise, incluindo os recursos de análise independentes de linguagem.

Embora essas engines sejam especializadas em 20 linguagens de programação, sua análise não se limita a essas linguagens. Elas também podem analisar código-fonte escrito em linguagens de programação ainda não oficialmente suportadas pela Syhunt.

Não é necessário selecionar o método Complete Paranoid para habilitar a análise independente de linguagem completa ao utilizar as engines Sastria AI. Todos os seus recursos estão disponíveis sempre que o modo Deep AI Audit ou Pure AI for selecionado, independentemente do método de análise.

### Engine Jet AI (JET-AI)

O JET-AI é um modelo de IA leve, projetado para aprimorar a análise de segurança da Syhunt por meio de tomadas de decisão rápidas assistidas por IA.

O JET-AI ainda está em desenvolvimento ativo e não foi integrado ao Syhunt. A integração completa está prevista para o início de 2027. O modelo já está incluído na distribuição de modelos em ISO, portanto os usuários que instalaram o pacote correspondente não precisarão baixar o modelo JET-AI separadamente quando a integração estiver disponível.

### Comparação da cobertura das engines de análise

| Recurso | Deterministic | Symbiotic AI | Sastria AI |
|---|---|---|---|
| Tecnologia de análise | Baseada em regras | Análise determinística e IA integradas | Raciocínio avançado por IA |
| Categorias de vulnerabilidades | 49 | 5 inicialmente | 42 |
| Detecção de segredos | Limitado | Suportado | Suportado |
| Linguagens de programação | 18 | 4 inicialmente, 20 planejadas | 20 com suporte especializado |
| Análise de IA independente de linguagem | — | Sim | Sim |
| Frameworks | 29 | 60+ | 50+ |
| GPU obrigatória | Não | Não | Sim |
| Aceleração por GPU | — | Suportado | Obrigatória |
| Serviços externos de IA necessários | Não | Não | Não |

A cobertura das engines individuais é complementar e pode se sobrepor. As quantidades de categorias de vulnerabilidades, linguagens de programação e frameworks não devem ser somadas para calcular a cobertura total de um modo de engine.

### Comparação da análise independente de linguagem

| Recurso | Engine Symbiotic AI | Engines Sastria AI |
|---|---|---|
| Métodos de análise diferentes de Complete Paranoid | Restrito para minimizar falsos positivos | Completo |
| Método de análise Complete Paranoid | Modo completo experimental | Completo |
| Análise de linguagens de programação não suportadas | Modo completo recomendado | Suportado em todos os métodos de análise |
| GPU obrigatória | Não | Sim |

Os modos de engine determinam quais engines de análise são ativadas, enquanto os métodos de análise determinam o escopo e a agressividade da avaliação de segurança. O comportamento da Symbiotic AI descrito acima aplica-se aos modos que ativam todos os seus recursos de análise, e não apenas a pontuação de confiança.

## Modos de engine disponíveis

### Symbiotic AI

Combina a análise determinística tradicional com a tecnologia Symbiotic AI da Syhunt, na qual a análise determinística e a inteligência artificial operam em conjunto como um sistema integrado.

Esse modo foi projetado para equilibrar profundidade de análise, desempenho e requisitos de hardware. Durante a análise estática, ativa todos os recursos das engines Symbiotic AI e Secrets AI, em conjunto com a engine determinística.

**Engines ativas em SAST (3):**

- Engine determinística (baseada em regras)
- Engine Symbiotic AI (Completo)
- Engine Secrets AI (Completo)

**Adição planejada:** Engine Jet AI (ainda não integrada).

**Disponibilidade:** SAST, DAST e MAST.  
**GPU obrigatória:** Não.  
**Identificador CLI:** `symb`

### Deep AI Audit

O modo de engine mais abrangente do Syhunt Hybrid NX. Combina as cinco engines de análise atualmente disponíveis, incluindo a análise determinística tradicional, Symbiotic AI e os modelos avançados de raciocínio por IA Sastria e SastriaTwin, para realizar análises de segurança mais aprofundadas.

As engines Sastria AI operam em paralelo com o fluxo combinado de análise das engines determinística, Symbiotic AI e Secrets AI. Esse modo foi projetado para avaliações de segurança abrangentes que se beneficiam de tecnologias complementares de análise determinística e baseada em IA.

**Engines ativas (5):**

- Engine determinística (baseada em regras)
- Engine Symbiotic AI (Completo)
- Engine Deep AI Audit (Sastria)
- Engine Deep AI Audit (SastriaTwin)
- Engine Secrets AI (Completo)

**Adição planejada:** Engine Jet AI (ainda não integrada).

**Disponibilidade:** SAST e MAST.  
**GPU obrigatória:** Sim.  
**Identificador CLI:** `deep`

### Pure AI

Realiza análise de segurança nativa de IA sem ativar a engine determinística clássica independente da Syhunt.

Esse modo ativa as quatro engines de análise baseadas em IA atualmente disponíveis, incluindo todos os recursos das engines Symbiotic AI e Secrets AI, além dos recursos avançados de raciocínio por IA de Sastria e SastriaTwin. As engines Sastria AI operam em paralelo com o fluxo combinado de análise Symbiotic AI e Secrets AI.

Embora a engine determinística independente não seja ativada, a engine Symbiotic AI mantém seus recursos de análise determinística e por IA inerentemente integrados.

**Engines ativas (4):**

- Engine Symbiotic AI (Completo)
- Engine Deep AI Audit (Sastria)
- Engine Deep AI Audit (SastriaTwin)
- Engine Secrets AI (Completo)

**Adição planejada:** Engine Jet AI (ainda não integrada).

**Disponibilidade:** SAST e MAST.  
**GPU obrigatória:** Sim.  
**Identificador CLI:** `pure`

### Augmented

Aprimora a análise determinística tradicional com avaliação de vulnerabilidades assistida por IA, pontuação de confiança e redução de falsos positivos. Também está prevista a incorporação da tecnologia JET-AI da Syhunt, atualmente em desenvolvimento, destinada a oferecer recursos mais amplos de tomada de decisão assistida por IA, além da redução de falsos positivos.

Diferentemente do modo Symbiotic AI, durante a análise estática, o modo Augmented utiliza a engine Symbiotic AI exclusivamente para pontuação de confiança e a engine Secrets AI exclusivamente para redução de falsos positivos, em vez de ativar todos os seus recursos de análise.

Esse modo foi projetado para usuários que desejam manter a detecção de vulnerabilidades tradicional baseada em regras, beneficiando-se da análise assistida por IA e da melhoria da qualidade dos resultados, sem exigir hardware de GPU.

**Engines ativas em SAST (3):**

- Engine determinística (baseada em regras)
- Engine Symbiotic AI (Apenas pontuação de confiança)
- Engine Secrets AI (Apenas redução de falsos positivos)

**Adição planejada:** Engine Jet AI (ainda não integrada).

**Disponibilidade:** SAST, DAST, MAST e AAST.  
**GPU obrigatória:** Não.  
**Identificador CLI:** `aug`

### Deterministic

Utiliza exclusivamente a engine de análise determinística clássica da Syhunt, sem ativar nenhuma engine baseada em IA.

Esse modo oferece a detecção tradicional de vulnerabilidades baseada em regras e mantém a abordagem clássica de análise sem IA disponível nas versões anteriores do Syhunt.

**Engine ativa (1):**

- Engine determinística (baseada em regras)

**Disponibilidade:** SAST, DAST, MAST e AAST.  
**GPU obrigatória:** Não.  
**Identificador CLI:** `det`

## Relatórios e remediação de vulnerabilidades com IA

### Pontuação de confiança da IA (AI Confidence Score)

A engine Symbiotic AI introduz uma pontuação de confiança da IA para vulnerabilidades reportadas, expressa em uma porcentagem de 0% a 100%. Essa pontuação indica o nível de confiança da engine de IA em uma vulnerabilidade reportada e ajuda os usuários a priorizar os resultados para revisão e validação.

A pontuação de confiança é distinta da severidade da vulnerabilidade e não deve ser interpretada como garantia de que um resultado seja um verdadeiro positivo.

A pontuação de confiança também está disponível no modo Augmented, no qual a engine Symbiotic AI opera no modo de pontuação de confiança apenas durante a análise estática.

### SurgicalPatch

SurgicalPatch é um recurso de remediação baseado em IA que gera exemplos de patches direcionados no código-fonte para vulnerabilidades reportadas. Na interface Web, a aba SurgicalPatch nos detalhes da vulnerabilidade exibe as alterações propostas no formato diff, permitindo aos usuários revisar adições e remoções e salvar o patch proposto.

O SurgicalPatch está disponível somente quando a análise Sastria AI está incluída na configuração de análise selecionada, por meio do modo de engine **Deep AI Audit** ou **Pure AI**.

Os patches gerados por IA são fornecidos como exemplos de remediação. Os usuários devem revisar, validar e testar cuidadosamente as alterações propostas antes de adotá-las, para garantir que sejam seguras, apropriadas e compatíveis com a aplicação.

## Requisitos de sistema

O Syhunt Hybrid NX pode executar os modos Symbiotic AI e Augmented sem GPU dedicada. Uma GPU compatível pode acelerar a análise Symbiotic AI e é necessária para os modos Deep AI Audit e Pure AI.

A tabela a seguir resume os requisitos básicos de sistema do Syhunt Hybrid NX 7.3.

| Componente | Requisitos |
|---|---|
| CPU | Mínimo de 4 processadores lógicos; 8 ou mais recomendados. Intel/AMD x86-64 nativo; Windows 11 em ARM é suportado via Prism. Linux em ARM não é suportado atualmente. |
| RAM | Mínimo de 32 GB; 64 GB recomendados. Análises simultâneas podem exigir memória adicional. |
| Armazenamento | 128 GB livres em SSD rápido, além de espaço para dados de análise; recomenda-se uma unidade de 1 TB. Sistemas físicos: SSD M.2 NVMe (PCIe 4.0+). Nuvem: NVMe ou SSD equivalente com velocidade de leitura de pelo menos 1 GB/s. |
| GPU para modelos avançados de IA | Windows 11 com GPU NVIDIA RTX compatível, ou macOS com processador Apple M3, M4 ou M5. |
| GPU recomendada para PC | NVIDIA RTX 5080 (16 GB de VRAM) ou NVIDIA RTX Spark N1X. |
| Exemplos de GPUs em nuvem | NVIDIA L4 (24 GB), A10G (24 GB) ou L40S (48 GB). |
| Sistemas operacionais (64 bits) | Windows 11, Windows Server 2019/2022/2025, macOS Sequoia 15.4.1 ou posterior (Apple Silicon), Ubuntu 22.04 LTS ou posterior, ou Debian 12 ou posterior. |
| Software adicional | Java ou Java Headless em Linux e macOS; Wine64 Stable quando binários nativos ainda não estiverem disponíveis. Git é opcional para análise de repositórios Git. |
| Acesso à Internet | Opcional, mas recomendado para análises de código e dinâmicas; determinados recursos exigem conectividade. |

A aceleração por GPU NVIDIA RTX no Linux está em desenvolvimento e segue um cronograma de lançamento separado. GPUs mais antigas ou de categoria inferior podem funcionar, mas a compatibilidade não é garantida e a análise aprofundada por IA pode ser significativamente mais lenta. HDDs e SSDs SATA também podem causar graves gargalos de desempenho.

No macOS, o Syhunt atualmente é executado por meio do Wine e do Rosetta 2 da Apple. O hardware não está incluído na licença de software.

Para informações detalhadas sobre compatibilidade de hardware, requisitos adicionais, limitações específicas de cada plataforma e resultados de benchmarks, consulte o documento oficial [Requisitos de sistema do Syhunt Hybrid NX (PDF)](https://www.syhunt.com/docs/various/syhunt-nx-system-requirements.pdf).

## Instalação dos modelos de IA

As engines de análise baseadas em IA introduzidas no Syhunt Hybrid NX exigem modelos de IA instalados localmente. Esses modelos são distribuídos separadamente pela Syhunt na forma de imagens ISO.

### Pacotes de instalação dos modelos

As seguintes imagens ISO estão disponíveis para download na Syhunt:

| Imagem ISO | Pacote |
|---|---|
| `syhunt-hybrid-nx.iso` | Modelos de IA do Syhunt Hybrid NX |
| `syhunt-hybrid-nx-deep.iso` | Modelos Deep AI do Syhunt Hybrid NX |

Cada imagem ISO contém seu próprio pacote de instalação de modelos e programas de instalação específicos para cada plataforma. O modelo JET-AI já está incluído na distribuição de modelos, embora sua integração ao Syhunt esteja prevista para o início de 2027. Não será necessário baixar adicionalmente o modelo JET-AI para os usuários que tiverem instalado o pacote correspondente.

### Instalação no Windows

1. Baixe a imagem ISO ou as imagens ISO apropriadas da Syhunt.
2. Monte a imagem ISO no Windows.
3. Abra a unidade montada.
4. Execute `setup.exe`.
5. Siga as instruções de instalação exibidas na tela.

Repita o procedimento de instalação para cada imagem ISO necessária.

### Instalação no Linux e macOS

1. Baixe a imagem ISO ou as imagens ISO apropriadas da Syhunt.
2. Monte a imagem ISO no seu sistema operacional.
3. Navegue até a imagem montada.
4. Execute `setup.jar` ou, alternativamente, execute `setup.sh` no terminal.
5. Siga as instruções de instalação.

Para iniciar o instalador baseado em Java a partir do terminal:

```sh
java -jar setup.jar
```

Como alternativa, para iniciar o instalador baseado em shell:

```sh
bash setup.sh
```

Repita o procedimento de instalação para cada imagem ISO necessária.

### Programas de instalação disponíveis

Ambas as imagens ISO contêm suas próprias cópias dos seguintes programas de instalação:

| Programa de instalação | Sistemas operacionais suportados |
|---|---|
| `setup.exe` | Windows |
| `setup.jar` | Linux e macOS |
| `setup.sh` | Linux e macOS |

Os modelos de IA são instalados localmente e utilizados diretamente pelas engines de análise baseadas em IA da Syhunt. Nenhum serviço externo de inferência de IA é necessário.

## Seleção de um modo de engine

### Web UI

Ao configurar uma análise na interface Web do Syhunt Hybrid, selecione o modo desejado na seção Engine Mode da interface de configuração da análise.

Os modos de engine disponíveis dependem do tipo de análise que está sendo configurada.

Symbiotic AI é o modo de engine padrão tanto para análise estática quanto para análise dinâmica na interface Web do Syhunt Hybrid NX.

### Interface de linha de comando (CLI)

Ao realizar análises por meio da interface de linha de comando, o modo de engine desejado pode ser especificado usando o parâmetro `-em` do comando `scancode` ou `scanurl`.

**Sintaxe do parâmetro:** `-em:[engine mode]`

#### Análise estática (scancode)

O comando `scancode` oferece suporte aos cinco modos de engine.

| Parâmetro | Modo de engine |
|---|---|
| `-em:symb` | Symbiotic AI |
| `-em:deep` | Deep AI Audit |
| `-em:pure` | Pure AI |
| `-em:aug` | Augmented |
| `-em:det` | Deterministic (Padrão) |

Se o parâmetro `-em` for omitido, o modo Deterministic será utilizado por padrão atualmente.

#### Análise dinâmica (scanurl)

O comando `scanurl` oferece suporte aos três modos de engine a seguir.

| Parâmetro | Modo de engine |
|---|---|
| `-em:symb` | Symbiotic AI (Padrão) |
| `-em:aug` | Augmented |
| `-em:det` | Deterministic |

Se o parâmetro `-em` for omitido, o modo Symbiotic AI será utilizado por padrão no NX.

Os modos Deep AI Audit (`deep`) e Pure AI (`pure`) não estão disponíveis ao utilizar o scanner dinâmico.

## Modos de engine padrão

Durante a fase inicial de lançamento do Syhunt Hybrid NX, o modo de engine padrão depende do scanner e da interface utilizada para iniciar uma análise.

| Scanner | Interface Web (NX) | CLI (NX) |
|---|---|---|
| Análise estática (SAST) | Symbiotic AI | Deterministic (`det`) |
| Análise dinâmica (DAST) | Symbiotic AI | Symbiotic AI (`symb`) |

O modo Deterministic foi mantido intencionalmente como padrão do comando `scancode` durante a fase inicial de lançamento, para preservar o comportamento existente e minimizar interrupções nos fluxos de análise automatizados, scripts e integrações de CI/CD.

A transição do modo padrão do `scancode` para Symbiotic AI está prevista para ocorrer após a primeira rodada de correções de bugs e atualizações de estabilização.

Para análise dinâmica, Symbiotic AI já é o modo de engine padrão tanto na interface Web quanto na interface de linha de comando.

Para garantir um comportamento de análise consistente entre versões futuras, recomenda-se que os usuários especifiquem explicitamente seu modo de engine preferido ao configurar análises automatizadas ou integrações de CI/CD.

## Licenciamento e disponibilidade

O acesso aos novos recursos baseados em IA introduzidos no Syhunt 7.3 não está automaticamente incluído nas licenças existentes e exige uma migração de licença paga.

Essa decisão reflete o investimento substancial em pesquisa, treinamento de modelos, recursos computacionais e desenvolvimento de software, bem como nosso compromisso contínuo de avançar, aprimorar e expandir esses novos recursos de IA em versões futuras.

O modo Deterministic permanece disponível para os atuais titulares de licenças sem exigir migração para o Syhunt Hybrid NX.

O acesso ao Syhunt Hybrid NX está sujeito à política de distribuição descrita em [IA responsável e disponibilidade da edição Community](#ia-responsável-e-disponibilidade-da-edição-community).
