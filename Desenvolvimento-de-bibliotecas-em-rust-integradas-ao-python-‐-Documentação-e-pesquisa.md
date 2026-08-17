## Pesquisa Bibliográfica

Segurança sem coletor de lixo, concorrência sem corrida de dados, abstração sem overhead e um compilador que garante segurança no alocamento de recursos[1], essas são as características de uma das linguagens de programação mais modernas e a queridinha de muitos desenvolvedores, Rust.
E falar sobre Rust é falar sobre segurança tanto pelo lado do desenvolvedor como do usuário, é uma linguagem amigável e eficiente, desenvolvida como uma alternativa moderna a linguagens de sistemas como C e C++, buscando combinar alto desempenho com maiores garantias de segurança, facilitando o desenvolvimento de sistemas operacionais, sistemas de alto desempenho, sistemas de navegadores, sistemas embarcados, entre outros. Rust se consolidou como uma linguagem de alta performance e que se preocupa com sua comunidade de desenvolvedores, que apoia a inclusão e diversidade e oferece suporte rápido.

> "Alguns grupos que estão sub-representados nas áreas de tecnologia gostaríamos especialmente de incluir na comunidade Rust, como mulheres (cis & trans), pessoas não binárias, pessoas de cor, falantes de outros idiomas além do inglês, pessoas que aprenderam programação mais tarde na vida (mais velhas ou apenas na faculdade, ou em um bootcamp como parte de uma mudança de carreira da meia-idade), pessoas com deficiência ou pessoas que têm diferentes estilos de aprendizagem" (NICHOLS, 2017).

Desse modo, a linguagem não é só pensada para ser como as outras, o rust surge para revolucionar, para incluir e respeitar quem está por trás dos sistemas, e ainda é type safety, isto é, impede operações inválidas ou não autorizadas sobre os dados.

Ademais, traz uma sintaxe clara e similar a de outras linguagens conhecidas, com uma ótima legibilidade, como é possível visualizar no trecho de código abaixo:

`fn main() { println!("Hello, world!"); } `

Sendo bastante parecida com C no uso de chaves, parênteses e ponto e vírgula, e uso de tipos estáticos. Rust também se inspira em linguagens como OCaml e Haskell com o sistema de casamento de padrões (match), a inferência avançada de tipos e o fato de que a última expressão de um bloco retorna um valor automaticamente sem precisar da palavra return, Erlang, especialmente pela influência da passagem de mensagens e de conceitos relacionados à concorrência, C# pensando nos atributos, Ruby pela sintaxe de bloco e várias outras linguagens.

Python, por sua vez, é uma linguagem de programação de alto nível datada de 1991 e muito famosa por ser fácil de ler, fácil de escrever e fácil de aprender. Atualmente, é muito utilizada no desenvolvimento de sistemas de inteligência artificial, análise de dados e automação. Python possui uma abstração muito forte da manipulação de recursos de hardware e gerenciamento de memória, utiliza tipagem dinâmica, permitindo que o tipo associado a um objeto seja determinado durante a execução do programa, permite sobrecarga de operadores e também oferece inteiros de precisão arbitrária, permitindo representar valores inteiros maiores que aqueles suportados por tipos inteiros de tamanho fixo, além de ser uma linguagem interpretada.

Python também apresenta desempenho inferior ao de Rust em tarefas computacionalmente intensivas, em parte devido ao maior overhead de execução associado à sua dinâmica de tipos e ao seu modelo de runtime, enquanto Rust utiliza compilação para código nativo e foi projetada para oferecer alto desempenho.

Diante disso, a grande proposta do nosso trabalho é como conciliar essas linguagens mesmo com suas diferenças de modo a produzir bibliotecas em rust para serem usadas em python, além de descrever e fornecer uma análise crítica a respeito do uso dessas linguagens, suas vantagens e desvantagens, diferenças e interoperabilidade. Assim, desenvolvemos uma visão mais abrangente em relação à linguagens e paradigmas de programação, consolidando nossos aprendizados ao longo do desenvolvimento.


## Contextualização Histórica

Rust é uma linguagem de programação relativamente nova. A versão 1.0, que promete a futura estabilidade sintática e semântica da linguagem, foi lançada em maio de 2015. Inicialmente um projeto pessoal de Graydon Hoare, funcionário da Mozilla — e posteriormente apoiado pela Mozilla para contribuir com o desenvolvimento de um novo browser engine "Servo" —, o Rust foi anunciado pela primeira vez em 2010[2].

A ideia central por trás da criação do Rust é o desenvolvimento de uma linguagem de programação de sistemas (de baixo nível) que apresente um modelo de gerenciamento de memória seguro, ao mesmo tempo em que incorpora elementos modernos como pattern matching, tipos de dados algébricos, funções de ordem superior (closures) e genéricos. Os princípios norteadores do desenvolvimento da linguagem são: a segurança de memória não deve ser comprometida, as abstrações não devem acarretar custo em tempo de execução e a praticidade é um objetivo fundamental.

A linguagem foi desenvolvida com o objetivo de substituir linguagens de programação de baixo nível (como C e C++) em seus respectivos domínios de aplicação. Um dos problemas mais significativos na programação em C/C++ é a segurança de memória. Os erros mais comuns envolvem ponteiros que referenciam regiões de memória inválidas (por exemplo, uso após liberação e acesso fora dos limites) e vazamentos de memória (memória que não está mais em uso, mas não foi devidamente deslocada).

Por esse motivo, uma das características mais importantes do Rust são as garantias de segurança de memória que ele oferece. Esse recurso é particularmente relevante para a programação concorrente e paralela, pois ajuda a evitar problemas típicos — e inerentes — a esses paradigmas de programação.

### Principais Conceitos

A integração entre Rust e Python baseia-se na criação de extensões nativas. Em vez de executar scripts inteiros em Rust, partes críticas do código são isoladas em bibliotecas estáticas ou dinâmicas compiladas em código de máquina e expostas como módulos no ecossistema Python. Esses são os principais conceitos dessa arquitetura:

- ABI / C-ABI (Application Binary Interface): O interpretador padrão do Python (CPython) é escrito em C e expõe uma API binária nativa. O Rust possui suporte para a chamada de funções externas via C-ABI, atuando como uma linguagem capaz de interagir diretamente no nível do CPython sem adicionar uma camada genérica pesada.

- Foreign Function Interface (FFI): É o mecanismo que permite que linguagens de programação distintas invoquem rotinas umas das outras. No ecossistema Rust-Python, o FFI faz a ponte direta entre a memória gerenciada pelo Python e a memória gerenciada pelo Rust.

- Bindings Ergonômicos (PyO3): Em vez de escrever FFI manual lidando diretamente com os ponteiros C, o ecossistema moderno utiliza o PyO3 — uma biblioteca que gera automaticamente o código FFI necessário utilizando macros procedurais em Rust (#[pyfunction], #[pymodule], #[pyclass]).

### Características Principais

- Segurança de Memória sem Garbage Collector, diferente das extensões tradicionais escritas em C ou C++, que são propensas a vazamentos de memória, double free ou buffer overflow, o Rust previne falhas de memória em tempo de compilação por meio dos conceitos de Ownership, Borrowing e Lifetimes.
- Liberação do GIL (Global Interpreter Lock), o Python limita a execução de threads simultâneas em CPU devido ao GIL. Em Rust, é possível liberar o GIL de forma segura durante a execução de tarefas computacionalmente intensivas, permitindo paralelismo real e computação multithreaded sem travar o interpretador.
- Mapeamento transparente de tipos, o PyO3 realiza a conversão automática de estruturas de dados nativas do Python (listas, dicionários, números, strings) para seus equivalentes em Rust (Vec, HashMap, inteiros nativos), minimizando a sobrecarga de adaptação.
- Empacotamento e Distribuição Nativos (Maturin), o processo de build gera arquivos binários dinâmicos, como .so no Linux/macOS ou .pyd no Windows, integrados ao sistema padrão de pacotes do Python (pip/wheel), tornando o uso muito mais simples

### Mecanismos de Funcionamento

A integração entre Rust e Python não exige a reescrita de sistemas inteiros. Seu funcionamento baseia-se no conceito de arquitetura híbrida, onde o Python atua como um orquestrador e uma interface acessível e fácil de usar, enquanto o Rust atua como um motor de execução, o componente encarregado de processar cargas pesadas de trabalho.

1. A Ponte entre as Duas Linguagens (A Camada de Conexão): Como o Python e o Rust lidam com dados de maneiras totalmente diferentes, eles não conseguem conversar diretamente sem um intermediário.
O mecanismo de funcionamento utiliza uma ferramenta de tradução e transição chamada PyO3. O PyO3 funciona como um "tradutor em tempo real" que realiza duas tarefas essenciais:
- Traduz Estruturas de Dados: Quando você envia uma lista ou um texto do Python para o Rust, o PyO3 converte esses dados para o formato que o Rust entende. Quando o Rust termina o processamento, o PyO3 converte o resultado de volta para um objeto do Python.
- Mapeia Funções: Ele registra as funções criadas em Rust no mapa de funções do Python, fazendo com que o Python enxergue o bloco de código escrito em Rust como se fosse um arquivo Python comum importado via import.

2. O Ciclo de Execução do Programa: Para entender a dinâmica de funcionamento na prática, pode-se dividir o fluxo de execução em quatro etapas principais:
- Chamada e Envio de Tarefa: O script Python inicia a execução normalmente. Quando chega a uma tarefa pesada (como um cálculo complexo ou processamento de arquivos), o Python chama a função em Rust como faria com qualquer outra biblioteca.
- Troca de Controle e Conversão: O controle do programa é transferido temporariamente do ambiente do Python para o binário em Rust. Os dados passados no parâmetro são ajustados e validados para garantir que a memória do Rust permaneça segura.
- Execução Isolada em Alta Velocidade: O Rust assume o processamento e executa os cálculos na velocidade nativa do computador. Se necessário, ele pode dividir a tarefa entre vários núcleos do processador simultaneamente sem ser paralisado pelas travas internas do interpretador Python (o mecanismo GIL).
- Devolução e Retorno: Concluída a tarefa, o Rust empacota o resultado final em uma estrutura compatível com o Python e devolve o controle da aplicação para o script Python, que continua sua execução normal sem perceber a transição.

3. O Mecanismo de Compilação e Empacotamento
Diferente dos scripts Python (que são interpretados linha por linha enquanto o programa roda), o código Rust precisa ser traduzido com antecedência para linguagem de máquina pura.
Para que essa biblioteca compilada possa ser usada de forma simples no Python, entra em cena uma ferramenta de empacotamento chamada Maturin:
- O Maturin pega o código Rust e a camada de tradução do PyO3, compila tudo e gera um pacote de extensão nativo (um arquivo no formato .wheel, similar a qualquer biblioteca baixada do ecossistema do Python).
- Uma vez instalado no ambiente virtual do Python, esse módulo compilado comporta-se como uma biblioteca tradicional, tornando o mecanismo de distribuição totalmente transparente para o usuário final.

### Aplicações Práticas da Tecnologia

- Análise e Processamento de Dados Massivos: A biblioteca Polars foi construída em Rust com bindings para Python, surgindo como uma alternativa até centenas de vezes mais rápida que o Pandas em determinados cenários.
- Validação de Dados e Parsing: O Pydantic v2 reescreveu todo o seu núcleo de validação em Rust (pydantic-core), atingindo ganhos expressivos de velocidade sem alterar a API pública em Python.
- Ferramentas de Desenvolvimento e Linters: O Ruff, um linter e formatador Python amplamente adotado no mercado, é escrito em Rust e consegue ser de 10 a 100 vezes mais rápido que ferramentas legadas como Flake8 e Black.
- Inteligência Artificial e Processamento de Linguagem Natural: O gerador de tokens do ChatGPT/OpenAI (Tiktoken) utiliza Rust para realizar a tokenização ultra-rápida de grandes volumes de texto consumidos por modelos de linguagem.


## Comparação do Rust com o Python

Embora Python seja versátil, seu desempenho em operações intensivas em CPU é limitado. Rust oferece a possibilidade de escrever trechos de código de alto desempenho que podem ser utilizados de maneira integrada como módulos em aplicações Python[3]. Considerando que o Rust apresenta uma maior eficiência em relação ao python, como já mencionado, o Rust também pode ser um aliado do python, e unir essas tecnologias permite o desenvolvimento de sistemas muito poderosos. Ferramentas como PyO3 e Maturin são usadas para essa conjugação. 

Um exemplo de sucesso da junção de Rust e Python é a própria biblioteca Pydantic V2 do Python, muito utilizada em aplicações Web com o framework  Fast Api, que ao ter seu núcleo reescrito em Rust, passou a apresentar um desempenho de 5 a 50 vezes maior que a versão anterior. [4] 

Além disso, ao considerar uma pesquisa realizada por Jakub Mańturz e Marek Miłosz documentada no artigo “Comparative analysis of Python and Rust: evaluating their combined impact on performance” notou-se que ao analisar o desempenho temporal comparando as linguagens de programação Python e Rust aplicadas a algoritmos de ordenação com uma amostra de 100 conjuntos de dados, cada um contendo 10.000 números inteiros não ordenados, variando de: 1 até 100.000.000, o Rust conseguiu concluir a ordenação em todos os algoritmos aplicados em um tempo significativamente inferior ao tempo que o python precisou para estruturar esses dados[5], isso se dá pelo fato de que o Rust é uma linguagem compilada de baixo nível que traduz o código diretamente para a máquina antes de rodar, enquanto o Python é uma linguagem interpretada que roda linha por linha em tempo de execução. Além disso, o Rust gerencia a memória de forma rígida sem coletor de lixo e permite o uso total de vários núcleos de CPU sem travas.

<div align="center">
  <img src="<img width="538" height="543" alt="Captura de tela 2026-08-15 233258" src="https://github.com/user-attachments/assets/3e4e2640-9cb9-494c-a8b9-a0fc603215fd" />" width="300" alt="Exemplo">
</div>
<img width="538" height="543" alt="Captura de tela 2026-08-15 233258" src="https://github.com/user-attachments/assets/3e4e2640-9cb9-494c-a8b9-a0fc603215fd" />

A imagem acima exibe os resultados obtidos com os testes utilizando os algoritmos de ordenação presentes no artigo citado[5].

<img width="1193" height="694" alt="Captura de tela 2026-08-15 235442" src="https://github.com/user-attachments/assets/2636b231-5f80-4e2e-af96-7febff933bb9" />

<img width="1186" height="548" alt="Captura de tela 2026-08-15 235551" src="https://github.com/user-attachments/assets/25ac9565-0651-482d-8efa-c7ad6cd9e2a3" />

<img width="1219" height="440" alt="Captura de tela 2026-08-15 235631" src="https://github.com/user-attachments/assets/c0bf8cd8-0a46-470f-b284-6bd803a590d7" />

As imagens acima foram retiradas do site oficial do Rust[6] onde é possível visualizar o Benchmark que eles fazem com outras linguagens de programação, nesse caso, com o python, e como é possível visualizar, o Rust segue demonstrando melhor performance nos diversos aspectos avaliados.

Mas você pode se perguntar, se Rust é tão bom assim, por que Python ainda é tão utilizado? E a resposta é simples, tudo depende do projeto, python apresenta uma ampla gama de bibliotecas e suporte para o desenvolvimento de IA, para as áreas de dados e automação, além de ter uma alta curva de aprendizado, ser mais rápida em contextos de treinamento de desenvolvedores e no próprio desenvolvimento por ser menos verbosa, acaba acelerando o desenvolvimento, por isso, uma alternativa melhor do que substituir a linguagem é poder utilizar o Rust para desenvolver bibliotecas para o python, aumentando o potencial da linguagem e tornando os projetos cada vez mais eficientes e poderosos, assim como aconteceu com o Pydantic.

## Exemplo prático da nossa aplicação
 
Este guia mostra como criar módulos Python escritos em Rust, usando o ecossistema **PyO3** + **maturin**. Isso é útil quando você precisa de desempenho (loops pesados, processamento numérico, paralelismo) mas quer manter a ergonomia do Python na camada de uso.
 
### Pré-requisitos
 
- **Rust** (via `rustup`) — [https://www.rust-lang.org/tools/install](https://www.rust-lang.org/tools/install)
- **Python 3.8+** — [https://www.python.org/downloads/](https://www.python.org/downloads/)
- **pip** (geralmente já vem com o Python)
Verifique as instalações:
 
```bash
rustc --version
python3 --version
pip3 --version
```
 
## Ambiente virtual (venv)
 
Recomenda-se isolar as dependências do projeto em um ambiente virtual Python, evitando conflitos com pacotes globais:
 
```bash
python3 -m venv .venv
```
 
Documentação oficial do `venv`: [https://docs.python.org/3/library/venv.html](https://docs.python.org/3/library/venv.html)
 
**macOS / Linux**
```bash
source .venv/bin/activate
```
 
**Windows (PowerShell)**
```powershell
.\.venv\Scripts\Activate.ps1
```
 
> Se o PowerShell bloquear a execução do script de ativação, rode `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` antes.
 
### Instalando o maturin
 
O [maturin](https://www.maturin.rs/) é a ferramenta padrão para compilar e empacotar projetos Rust como pacotes Python (wheels), cuidando de toda a integração entre `cargo` e `pip`.
 
```bash
pip3 install maturin
```
 
- Repositório oficial: [https://github.com/PyO3/maturin](https://github.com/PyO3/maturin)
- Documentação: [https://www.maturin.rs/](https://www.maturin.rs/)
### Criando o projeto
 
```bash
maturin init
```
 
O comando pergunta qual *binding* usar. Selecione **pyo3** — é a biblioteca Rust mais madura e recomendada para expor código Rust como módulos Python nativos.
 
- Documentação do PyO3: [https://pyo3.rs/](https://pyo3.rs/)
- Repositório: [https://github.com/PyO3/pyo3](https://github.com/PyO3/pyo3)
Isso gera a seguinte estrutura:
 
```
meu_projeto/
├── Cargo.toml       # dependências e metadados do projeto Rust
├── pyproject.toml   # configuração de build para o Python (backend = maturin)
├── src/
│   └── lib.rs       # código Rust com as funções expostas ao Python
└── .venv/           # ambiente virtual Python (se criado antes)
```
 
| Arquivo | Função |
|---|---|
| `Cargo.toml` | Define nome do crate, versão e dependências Rust (como `pyo3`), similar ao `package.json` ou `requirements.txt` |
| `pyproject.toml` | Informa ao `pip`/`maturin` como empacotar o projeto como módulo Python instalável |
| `src/lib.rs` | Ponto de entrada do código Rust — onde as funções e módulos expostos ao Python são declarados |
 
### Expondo funções Rust para o Python
 
Dentro de `lib.rs`, o `pyo3` fornece macros de atributo que fazem a ponte entre Rust e Python:
 
- **`#[pyfunction]`** — transforma uma função Rust comum em uma função chamável diretamente do Python. O PyO3 gera automaticamente o código de conversão de tipos (ex: `i32` ↔ `int`, `String` ↔ `str`).
- **`#[pymodule]`** — define o módulo Python que será gerado pela compilação, registrando dentro dele as funções, classes e submódulos que devem ficar visíveis para o `import` no Python.
Referência da API de macros: [https://docs.rs/pyo3/latest/pyo3/](https://docs.rs/pyo3/latest/pyo3/)
 
Exemplo:
 
```rust
use pyo3::prelude::*;
 
#[pyfunction]
fn somar(a: i32, b: i32) -> PyResult<i32> {
    Ok(a + b)
}
 
#[pymodule]
fn meu_projeto(_py: Python, m: &PyModule) -> PyResult<()> {
    m.add_function(wrap_pyfunction!(somar, m)?)?;
    Ok(())
}
```
 
O nome da função em `#[pymodule]` deve corresponder ao nome do módulo definido em `Cargo.toml` (campo `[lib] name = "..."`), pois é esse nome que o Python usará no `import`.
 
Após compilado (veja seção de compilação abaixo), o módulo pode ser importado normalmente:
 
```python
import meu_projeto
 
print(meu_projeto.somar(2, 3))  # 5
```
 
### Sobre o PyResult
 
`PyResult<T>` é o tipo de retorno que o PyO3 usa para tornar o sistema de erros do Rust compatível com o modelo de exceções do Python. Ele é, na prática, um alias para `Result<T, PyErr>`.
 
**Por que isso é necessário:**
 
- Rust não tem exceções. Erros são valores explícitos do tipo `Result<T, E>`, retornados como `Ok(valor)` em caso de sucesso ou `Err(erro)` em caso de falha. O chamador é obrigado a tratar essa possibilidade em tempo de compilação.
- Python trata erros por meio de exceções (`try`/`except`), lançadas e capturadas em tempo de execução.
Quando uma função anotada com `#[pyfunction]` retorna `Err(...)`, o PyO3 intercepta esse valor na fronteira Rust→Python e o converte automaticamente em uma exceção Python real (`ValueError`, `RuntimeError`, `ZeroDivisionError`, etc.), em vez de propagar um `Result` do Rust — que o Python não saberia interpretar.
 
Lista de exceções prontas fornecidas pelo PyO3: [https://docs.rs/pyo3/latest/pyo3/exceptions/index.html](https://docs.rs/pyo3/latest/pyo3/exceptions/index.html)
 
Exemplo com tratamento de erro:
 
```rust
use pyo3::exceptions::PyZeroDivisionError;
 
#[pyfunction]
fn dividir(a: f64, b: f64) -> PyResult<f64> {
    if b == 0.0 {
        Err(PyZeroDivisionError::new_err("divisão por zero"))
    } else {
        Ok(a / b)
    }
}
```
 
No Python, o erro chega como uma exceção nativa, tratável da forma usual:
 
```python
try:
    meu_projeto.dividir(10, 0)
except ZeroDivisionError as e:
    print(f"Erro: {e}")
```
 
### Compilando o módulo
 
Rust é uma linguagem **compilada**: o código-fonte é traduzido para código de máquina antes da execução. Python é **interpretado**: o código é lido e executado linha a linha por uma máquina virtual (CPython, por padrão).
 
Por isso, o código Rust não pode ser simplesmente "importado" pelo Python como um `.py` qualquer — ele precisa primeiro ser compilado em uma extensão binária nativa (`.so` no Linux/macOS, `.pyd` no Windows) que o interpretador Python saiba carregar. É exatamente essa ponte que o `maturin` automatiza.
 
### Modo desenvolvimento
 
```bash
maturin develop
```
 
Compila o crate Rust e instala o módulo resultante diretamente no `.venv` ativo, tornando-o disponível para `import` imediatamente. É o comando usado durante o desenvolvimento, para testar mudanças rapidamente.
 
> Dica: use `maturin develop --release` quando quiser testar com otimizações de performance ativadas, sem precisar gerar um wheel completo.
 
### Build de distribuição
 
```bash
maturin build --release
```
 
Gera um pacote `.whl` otimizado dentro de `target/wheels/`, pronto para ser distribuído ou instalado em outra máquina:
 
```bash
pip install target/wheels/meu_projeto-*.whl
```
 
### Publicando no PyPI (opcional)
 
Se o objetivo é distribuir a biblioteca publicamente:
 
```bash
maturin publish
```
 
Isso builda e envia o pacote direto para o [PyPI](https://pypi.org/), exigindo uma conta e token de API configurados. Guia oficial: [https://www.maturin.rs/distribution.html](https://www.maturin.rs/distribution.html)
 
### Referências adicionais
 
- PyO3 User Guide (guia completo, com exemplos de classes, async, numpy, etc.): [https://pyo3.rs/latest/](https://pyo3.rs/latest/)
- Maturin User Guide: [https://www.maturin.rs/](https://www.maturin.rs/)
- Repositório de exemplos oficiais do PyO3: [https://github.com/PyO3/pyo3/tree/main/examples](https://github.com/PyO3/pyo3/tree/main/examples)
- Rust Book (para quem está começando com Rust): [https://doc.rust-lang.org/book/](https://doc.rust-lang.org/book/)
- Instalação do Rust via rustup: [https://www.rust-lang.org/tools/install](https://www.rust-lang.org/tools/install)

## Interoperabilidade com Python

No geral, o Python se torna uma linguagem de programação bastante eficiente, se tratando do fluxo de desenvolvimento de um projeto, por conta de sua abordagem interpretada e tipagem dinâmica dos dados, além de não necessitar de um compilador para ser executado. 

Porém, quando se trata de tarefas e cálculos mais complexos, que exigem mais desempenho da CPU e controle de memória, o python pode ter gargalos e ser menos eficiente no processo. 

Por isso, a integração do Rust, com o auxílio do Py03 e Maturin, é uma ótima opção para unir os benefícios de uma linguagem de baixo nível ao python, como a performance e segurança do código, a compilação nativa e a tipagem estática de dados, que são úteis para promover o desempenho dos processos. [7]

Dessa forma, o projeto final se torna eficiente com a integração ao Rust, mas sem perder a capacidade e facilidade de manutenção, extensão e compartilhamento dos códigos em Python.

## Análise Crítica

A integração entre Rust e Python deu-se na engenharia de software como uma alternativa viável a aplicações e projetos que precisem combinar de forma eficiente a produtividade do Python com um maior desempenho. Neste contexto, ferramentas como a biblioteca PyO3 e o Maturin tornaram possível desenvolver, compilar e distribuir bibliotecas Rust - como já tratado neste relatório - como módulos da linguagem Python, reduzindo a complexidade da interoperabilidade entre estes diversos componentes[3], por exemplo: a biblioteca Pydantic V2, cujo núcleo foi totalmente reescrito utilizando Rust e apresentou ganhos  de desempenho em determinados cenários[4], embora estes resultados não signifiquem necessariamente uma superioridade da aplicação de Rust ao código em Python puro (pois são componentes complementares na indústria de desenvolvimento), mas demonstram que a combinação pode ser vantajosa quando existem gargalos computacionais bem definidos.

Os benefícios da aplicação do Rust, entretanto, não devem ser atribuídos indistintamente ao _memory management_, desempenho e à concorrência, uma vez que a linguagem Python utiliza principalmente contagens de referências, complementada por um mecanismo de coleta de referências de forma cíclica, enquanto o interpretador nativo limita a execução concorrente de qualquer código Python no modelo tradicional da aplicação. Rust, por outro lado, utiliza _ownership_, _borrowing_ e o sistema de tipos para garantir segurança de memória e permitir uma concorrência segura[1], trazendo à tona a principal diferença que não reside simplesmente na existência ou ausência de um _garbage collector_, mas sim na forma como cada linguagem estrutura a segurança, a memória e a concorrência.

Apesar dos benefícios descritos e do esforço advindo da comunidade desenvolvedora do Rust, a adoção de Rust aumenta também a complexidade do código onde será implementado, obrigando a equipe a lidar com uma curva de aprendizado maior pela existência de conceitos distintos àqueles presentes em outras ferramentas e linguagens mais difundidas no mercado e indústria desenvolvimentista como o _ownership_ e o _borrowing_. Isto, atrelado à compilação e distribuição de código nativo para diferentes sistemas operacionais, arquiteturas de sistema e versões do Python, traz desfalques na portabilidade recorrente, e mesmo que ferramentas como o Maturin reduzam parte desse empecilho, existem também custos adicionais no tocante à manutenção e à infraestrutura que não estão presentes em uma aplicação exclusivamente construída em torno da linguagem Python.

Em suma, a utilização de Rust é mais justificada por suas características estudadas em componentes com elevada demanda de processamento da CPU ou necessidade de um maior controle e segurança. Enquanto que projetos simples, devido à versatilidade de rápida prototipação e iteração ou majoritariamente orientados a I/O podem não obter benefícios claros que compensem toda esta complexidade adicional, criando um _trade-off_ extra que deve ser avaliado anterior à escolha da implementação destas tecnologias em paralelo ao Python nativo.

## Referências

[1] BOEIRA, Julia Naomi. Programação Funcional e Concorrente em Rust. Editora Casa do Código, 2018.

[2] WIKIPEDIA CONTRIBUTORS. Rust (programming language). Disponível em: <https://en.wikipedia.org/w/index.php?title=Rust_(programming_language)&oldid=1369657030>. Acesso em: 17 ago. 2026.

[3] Medium. Disponível em: <https://medium.com/@mdbaraujo/pyo3-integra%C3%A7%C3%A3o-entre-rust-e-python-4afbbf7f9bbe>. Acesso em: 16 ago. 2026.

[4] Pydantic 1 vs 2: A Speed Comparison, https://janhendrikewers.uk/pydantic-1-vs-2-a-benchmark- test, [21.11.2024].

[5] MROCZEK, Przemysław; MAŃTURZ, Jakub; MIŁOSZ, Marek. Análise comparativa de Python e Rust: avaliando seu impacto combinado no desempenho. Revista do Instituto de Ciências da Computação , v. 137-141, 2025. 

[6] BRASIL, Comunidade Rust. Rust vs Python 2026: Comparação Completa. Disponível em: <https://rustlang.com.br/blog/rust-vs-python-2026/>. Acesso em: 16 ago. 2026.

[7] MATTHIEUL. How to Mix Rust and Python in Your Project. Disponível em: <https://medium.com/@MatthieuL49/a-mixed-rust-python-project-24491e2af424>. Acesso em: 16 ago.. 2026.

[8] KLABNIK, Steve; NICHOLS, Carol; KRYCHO, Chris. The Rust Programming Language. Rust Documentation, [s.d.]. Disponível em:[ https://doc.rust-lang.org/book/](https://doc.rust-lang.org/book/). Acesso em: 16 ago. 2026. 

[9] INTRODUCTION - Maturin User Guide. Maturin, [s.d.]. Disponível em:[ https://www.maturin.rs/](https://www.maturin.rs/). Acesso em: 16 ago. 2026. 

[10] INTRODUCTION - PyO3 user guide. PyO3, [s.d.]. Disponível em:[ https://pyo3.rs/v0.29.2/](https://pyo3.rs/v0.29.2/). Acesso em: 16 ago. 2026.
