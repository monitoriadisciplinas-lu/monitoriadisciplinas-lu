# Lista de Exercícios — DIP (Princípio da Inversão de Dependência)

**Disciplina:** Métodos Avançados de Programação (MAP) — UEPB  
**Professora:** Luciana de Queiroz Leal Gomes  
**Monitores:** Allan Guilherme, João Victor, Luíz Inacio  

**Instruções:**
- Os códigos estão em Java
- Tente resolver cada questão antes de consultar o [gabarito](Gabarito_Lista_DIP.md)

---
 

### Questão 1 - Relatório de vendas
**Tópicos:** Alto e baixo nível, cuidados no uso de DIP, injeção de dependência e Composition Root · **Autor:** Allan Guilherme

Uma loja gera um relatório mensal de vendas. Um desenvolvedor escreveu:

```java
public class VendaDaoPostgres {
    public List<Venda> buscarDoMes(int mes) {
        List<Venda> vendas = new ArrayList<>();
        // SELECT * FROM vendas WHERE mes = ...
        return vendas;
    }
}

public interface Exportador {
    void exportar(String conteudo);
    void configurarFonteItext(String fonte);
}

public class ExportadorPdfItext implements Exportador {
    @Override
    public void exportar(String conteudo) {
        // gera o PDF usando a biblioteca iText...
    }

    @Override
    public void configurarFonteItext(String fonte) {
        // configura a fonte no iText...
    }
}

public class RelatorioDeVendas {
    private VendaDaoPostgres dao = new VendaDaoPostgres();
    private Exportador exportador = new ExportadorPdfItext();

    public void gerar(int mes) {
        List<Venda> vendas = dao.buscarDoMes(mes);
        double total = 0;
        for (int i = 0; i < vendas.size(); i++) {
            total += vendas.get(i).getValor();
        }
        exportador.configurarFonteItext("Arial");
        exportador.exportar("Total de vendas do mês " + mes + ": R$ " + total);
    }
}
```

O desenvolvedor diz: *“Apliquei DIP, porque criei a interface `Exportador`.”*

**Responda:**
1. Quem é o módulo de alto nível e quem são os de baixo nível?
2. Você concorda com o desenvolvedor? Aponte **três** problemas no código. Quando um problema corresponder a um dos cuidados no uso de DIP vistos em aula, diga qual.
3. O que impede, hoje, de testar o método `gerar()` sem um banco Postgres e sem gerar um PDF de verdade?
4. Refatore o código aplicando DIP e escreva o Composition Root.
5. Depois da sua refatoração, o que é preciso mudar para o relatório ser exportado em **CSV** em vez de PDF?

---

### Questão 2 - Sistema de empréstimos de uma biblioteca
**Tópicos:** Estabilidade, acoplamento, direção das dependências e fluxo de execução · **Autor:** Luíz Inacio

**Nível:** intermediário

<details>
<summary><b>O que estudar antes de resolver</b></summary>

Conteúdos do [material de apoio](DIP_Material_de_apoio.pdf):

- **Estabilidade:** de quem uma classe deve depender?
- **Classes estáveis, instáveis e acoplamento:** como proteger as regras de negócio de mudanças técnicas.
- **Princípio da Inversão de Dependência:** direção das dependências entre os módulos.
- **Dependências do código-fonte e fluxo de execução:** entenda a diferença entre os dois conceitos.

**Dica:** observe não apenas os tipos dos atributos, mas também os pacotes e as importações das classes.

</details>

Uma biblioteca universitária está desenvolvendo um sistema para gerenciar empréstimos de livros. Uma das regras de negócio estabelece que um livro não pode ser emprestado enquanto possuir outro empréstimo ativo.

O desenvolvedor dividiu o sistema em dois módulos: `negocio` e `infraestrutura`, organizados da seguinte forma:

```text
src/
├── negocio/
│   └── EmprestimoService.java
│
└── infraestrutura/
    ├── RepositorioEmprestimos.java
    └── RepositorioEmMemoria.java
```

O código atual é este:

```java
package infraestrutura;

public interface RepositorioEmprestimos {
    boolean possuiEmprestimoAtivo(String codigoLivro);
    void registrar(String matricula, String codigoLivro);
}
```

```java
package infraestrutura;

import java.util.HashMap;
import java.util.Map;

public class RepositorioEmMemoria implements RepositorioEmprestimos {

    private final Map<String, String> emprestimos = new HashMap<>();

    @Override
    public boolean possuiEmprestimoAtivo(String codigoLivro) {
        return emprestimos.containsKey(codigoLivro);
    }

    @Override
    public void registrar(String matricula, String codigoLivro) {
        emprestimos.put(codigoLivro, matricula);
    }
}
```

```java
package negocio;

import infraestrutura.RepositorioEmprestimos;

public class EmprestimoService {

    private final RepositorioEmprestimos repositorio;

    public EmprestimoService(RepositorioEmprestimos repositorio) {
        this.repositorio = repositorio;
    }

    public boolean emprestar(String matricula, String codigoLivro) {
        if (repositorio.possuiEmprestimoAtivo(codigoLivro)) {
            return false;
        }

        repositorio.registrar(matricula, codigoLivro);
        return true;
    }
}
```

O desenvolvedor afirma: *“Como utilizamos uma interface e não dependemos diretamente de uma implementação concreta, o módulo de negócio está completamente independente da infraestrutura.”*

Entretanto, futuramente, a biblioteca pretende substituir o armazenamento em memória por um **banco de dados**.

**Responda:**

1. Considerando as responsabilidades dos módulos `negocio` e `infraestrutura`, qual deles deveria ser mais estável? Justifique considerando os conceitos apresentados em aula.
2. Você concorda com a afirmação do desenvolvedor? Analise a organização dos módulos e as importações presentes no código.
3. Represente a direção atual das dependências entre os módulos e reorganize a estrutura do projeto de acordo com o DIP. Indique quais arquivos e importações precisam ser alterados.
4. Após a reorganização, quando o método `emprestar()` for executado, os métodos da implementação concreta do repositório continuarão sendo chamados? Explique a diferença entre a direção das dependências do código-fonte e o fluxo de execução.
5. Caso a biblioteca passe a utilizar um banco de dados, quais módulos precisarão ser modificados ou ampliados? A regra de negócio que impede empréstimos duplicados precisará ser alterada? Justifique.
 
---
 
### Questão 3 - [título]
**Tópico:** [ ] · **Autor:** [ ]
 
<!-- enunciado -->
 
---
 
