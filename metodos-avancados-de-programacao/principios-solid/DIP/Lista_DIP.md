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

### Questão 2 - [título]
**Tópico:** [ ] · **Autor:** [ ]
 
<!-- enunciado -->
 
---
 
### Questão 3 - [título]
**Tópico:** [ ] · **Autor:** [ ]
 
<!-- enunciado -->
 
---
 
