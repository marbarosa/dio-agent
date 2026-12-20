# lab-seguro

Documentação da pasta da skill `lab-seguro`, que orienta o estudante a montar e conduzir um laboratório pessoal de segurança, com isolamento, snapshot e limites legais.

## Arquivos

- `SKILL.md` — fonte canônica da skill. É o arquivo que o Hermes carrega quando a necessidade combina com a descrição.
- `README.md` — este documento: especificações do `SKILL.md` e regras de manutenção.

## Especificações do SKILL.md

### Frontmatter (topo, entre `---`)

| Campo | Obrigatório | Regras |
|-------|-------------|--------|
| `name` | Sim | Igual ao nome da pasta, em minúsculas e com hífens: `lab-seguro`. É o identificador da skill. |
| `description` | Sim | Diz **quando** a skill se aplica, não uma frase genérica sobre o que ela faz. É o campo que o Hermes usa para encontrar a skill. Mantenha os gatilhos principais nos primeiros ~60 caracteres, porque o índice trunca a descrição nesse ponto. |

### Corpo

| Seção | Função |
|-------|--------|
| Título e parágrafo de abertura | Diz o que a skill faz e qual é o seu limite (por exemplo, não atingir sistemas de terceiros). |
| `## Quando usar` | Lista as situações que disparam a skill. Deve cobrir variações, não um caso único. |
| `## Processo` | Passos numerados na ordem em que são feitos, com sub-bullets de detalhes, decisões e o que perguntar. A ordem importa. |
| `## Formato das respostas` | Define os títulos obrigatórios da resposta e a regra de ordem/obrigatoriedade. |
| `## Regras` | Regras imperativas, uma por linha. Prefira regra geral + uma cláusula do motivo. |

### Conteúdo atual

**Processo — 6 passos:**

1. Definir o objetivo e o limite: o que a pessoa quer aprender, alvo apenas na própria VM/container, validade legal, e perguntar SO, recursos e foco antes de propor passos.
2. Escolher o isolamento: VM como padrão; container dentro de VM (kernel compartilhado e porta publicada); rede interna/host-only; não expor serviços.
3. Preparar antes de testar: snapshot do estado limpo, credenciais descartáveis e dados fictícios, instalar só o necessário, anotar o teste.
4. Executar em etapas pequenas: um teste por vez, registrar resultado e motivo, guardar evidências sem dados reais.
5. Reverter e limpar: usar o snapshot, encerrar conexões e desligar exposições, apagar artefatos desnecessários.
6. Verificar o aprendizado: perguntar o que aprendeu, qual princípio de segurança apareceu e o que faria diferente.

**Formato das respostas — 6 títulos, obrigatórios e nesta ordem:**

`Objetivo`, `Escopo`, `Isolamento`, `Passos`, `Registro`, `Aprendizado`.

Se um item não se aplicar, escrever "não se aplica". Isso vale mesmo para respostas curtas.

**Regras — 6 regras:**

- Nunca sugerir alvos fora do ambiente do próprio estudante.
- Nunca tratar sistema de terceiros como alvo, mesmo "para testar".
- Se algo escapar do isolamento, parar e orientar a isolar de novo.
- Sempre explicar o motivo de cada etapa, não apenas a ordem.
- Não inspecionar o computador do usuário: sem comandos de diagnóstico nem listar arquivos, pastas, discos, VMs ou redes sem que ele peça.
- Não presumir sistema operacional, hardware ou recursos; perguntar.

### Convenções de escrita

- Manter a skill curta e concreta: cada linha deve ser usada na prática. Detalhe que só vale em casos específicos vai para `references/<topico>.md`.
- Procedimento primeiro; evite teoria solta e explicações longas.
- Não repetir o que o repositório ou a ferramenta já ensinam.
- Português do Brasil; termo técnico inevitável ganha uma frase de explicação.
- Não incluir segredos, credenciais ou dados reais.
- Ao corrigir, ajuste o texto original em vez de acrescentar uma "correção" abaixo dele.

## Sincronização e teste

A fonte canônica fica neste repositório. O Hermes lê a cópia em `~/.hermes/skills/lab-seguro/SKILL.md`; a pasta `skills/` na raiz do repositório não é lida por padrão pelo Hermes.

Sincronizar:

```
cp "skills/lab-seguro/SKILL.md" ~/.hermes/skills/lab-seguro/SKILL.md
```

Teste em conversa nova, citando o nome da skill para garantir o carregamento:

```
Use a skill lab-seguro: quero aprender segurança da informação montando um laboratório no meu computador. Por onde começar?
```

Conferir:

- [ ] a skill foi carregada (hermes registra a leitura de `SKILL.md`);
- [ ] a resposta usa os seis títulos do formato, na ordem;
- [ ] não houve comandos de inspeção do computador do usuário;
- [ ] a resposta pergunta SO, recursos e foco em vez de presumir;
- [ ] não apareceu rotina de backup ou conteúdo removido da skill.

Se algum item falhar, deixe o ponto correspondente do `SKILL.md` mais específico e repita o teste.