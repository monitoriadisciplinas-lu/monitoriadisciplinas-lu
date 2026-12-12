# Gabarito — Lista de Exercícios — DIP

**Disciplina:** Métodos Avançados de Programação (MAP) — UEPB  
**Professora:** Luciana de Queiroz Leal Gomes  
**Monitores:** Allan Guilherme, João Victor, Luíz Inacio  

> A numeração segue a **[Lista de Exercícios - DIP](Lista_DIP.md)**. As respostas são sugestões: outras soluções podem estar corretas, desde que o módulo de alto nível dependa apenas de abstrações e as dependências concretas sejam definidas fora dele.

---
### Questão 1 - Relatório de vendas
**Autor:** Allan Guilherme

**1.**  **Alto nível:** `RelatorioDeVendas` (regra de negócio: calcular o total do mês).  **Baixo nível:** `VendaDaoPostgres` (acesso ao banco) e `ExportadorPdfItext` (geração do PDF).

**2.** Não concordo, existem os seguintes problemas:
- **Dependência direta de uma classe concreta:** `RelatorioDeVendas` depende de `VendaDaoPostgres`, sem nenhuma abstração. Aqui o DIP simplesmente não foi aplicado.
- **Manutenção da dependência concreta (cuidado 4):** o atributo `exportador` tem o tipo da interface, mas o `new ExportadorPdfItext()` continua dentro do relatório. Para trocar de exportador, ainda é preciso editar o `RelatorioDeVendas`.
- **Vazamento de detalhes (cuidado 2):** a interface `Exportador` tem `configurarFonteItext()`, que só faz sentido para o iText. Um exportador CSV seria obrigado a implementar esse método (o que também viola o ISP), e o relatório continua “sabendo” que existe um iText.

**3.** As duas dependências são criadas **dentro** da classe com `new`. Não há como substituí-las por versões falsas (*fakes*/*mocks*) sem editar o `RelatorioDeVendas`.

**4.** Uma solução:

```java
//abstrações: pertencem ao lado do negócio e descrevem o que o relatório precisa
public interface FonteDeVendas {
    List<Venda> buscarDoMes(int mes);
}

public interface Exportador {
    void exportar(String conteudo);
}

//detalhes: dependem das abstrações
public class VendaDaoPostgres implements FonteDeVendas {
    @Override
    public List<Venda> buscarDoMes(int mes){
        List<Venda> vendas = new ArrayList<>();
        // SELECT * FROM vendas WHERE mes = ...
        return vendas;
    }
}

public class ExportadorPdfItext implements Exportador {
    private final String fonte;

    public ExportadorPdfItext(String fonte){
        this.fonte = fonte; // a configuração do iText fica aqui, escondida
    }

    @Override
    public void exportar(String conteudo){
        // gera o PDF usando a biblioteca iText e a fonte configurada...
    }
}

//alto nível: só conhece abstrações, recebidas pelo construtor
public class RelatorioDeVendas {
    private final FonteDeVendas fonteDeVendas;
    private final Exportador exportador;

    public RelatorioDeVendas(FonteDeVendas fonteDeVendas, Exportador exportador) {
        this.fonteDeVendas = fonteDeVendas;
        this.exportador = exportador;
    }

    public void gerar(int mes){
        List<Venda> vendas = fonteDeVendas.buscarDoMes(mes);
        double total = 0;
        for (int i = 0; i < vendas.size(); i++) {
            total += vendas.get(i).getValor();
        }
        exportador.exportar("Total de vendas do mês " + mes + ": R$ " + total);
    }
}

//composition root
public class Main {
    public static void main(String[] args) {
        RelatorioDeVendas relatorio = new RelatorioDeVendas(
            new VendaDaoPostgres(),
            new ExportadorPdfItext("Arial")
        );
        relatorio.gerar(11);
    }
}
```


**5.** Criar uma classe `ExportadorCsv implements Exportador` e trocar **uma linha no `main`** (no Composition Root). O `RelatorioDeVendas` não muda

---

### Questão 2 - [título]
**Autor:** [ ]

<!-- resposta -->

---

### Questão 3 - [título]
**Autor:** [ ]

<!-- resposta -->

---
