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
 
### Questão 3 - Aviso de média por e-mail e WhatsApp
**Tópicos:** Injeção × inversão de dependência, cuidados no uso de DIP e testes com *fake* · **Autor:** João Victor

**Nível:** intermediário

<details>
<summary><b>O que estudar antes de resolver</b></summary>

Seções do [material de apoio](DIP_Material_de_apoio.pdf):

- **DIP × Injeção de Dependência × Inversão de Controle:** o que cada um responde.
- **Estabilidade: de quem uma classe deve depender?** A quem a abstração deve servir.
- **Cuidados (o que costuma confundir):** releia os quatro e procure qual aparece no código.
- **Exemplo 1 (`PedidoService`):** como montar o Composition Root e um *fake*.

**Dica:** leia os métodos da interface e pergunte se eles fariam sentido para uma tecnologia diferente.

</details>

O sistema acadêmico avisa por e-mail os alunos que ficaram com média abaixo de 7,0. O código atual é este:

```java
public class Aluno {
    private final String nome;
    private final String email;
    private final String telefone;
    private final List<Double> notas;

    public Aluno(String nome, String email, String telefone, List<Double> notas) {
        this.nome = nome;
        this.email = email;
        this.telefone = telefone;
        this.notas = notas;
    }

    public String getNome() { return nome; }
    public String getEmail() { return email; }
    public String getTelefone() { return telefone; }
    public List<Double> getNotas() { return notas; }
}

public interface ClienteSmtp {
    void conectar(String servidor, int porta);
    void enviarMime(String cabecalhos, String corpo);
    void desconectar();
}

public class ClienteGmail implements ClienteSmtp {
    @Override
    public void conectar(String servidor, int porta) {
        // abre a conexão SMTP...
    }

    @Override
    public void enviarMime(String cabecalhos, String corpo) {
        // envia o e-mail...
    }

    @Override
    public void desconectar() {
        // fecha a conexão...
    }
}

public class CalculadoraDeMedia {
    public double calcular(List<Double> notas) {
        double soma = 0;
        for (double nota : notas) {
            soma += nota;
        }
        return soma / notas.size();
    }
}

public class AvisoDeMedia {
    private final ClienteSmtp smtp;
    private final CalculadoraDeMedia calculadora;

    public AvisoDeMedia(ClienteSmtp smtp, CalculadoraDeMedia calculadora) {
        this.smtp = smtp;
        this.calculadora = calculadora;
    }

    public void avisar(Aluno aluno) {
        double media = calculadora.calcular(aluno.getNotas());
        if (media < 7.0) {
            smtp.conectar("smtp.gmail.com", 587);
            smtp.enviarMime(
                "To: " + aluno.getEmail() + "\r\nSubject: Sua média",
                "Olá, " + aluno.getNome() + ". Sua média foi " + media);
            smtp.desconectar();
        }
    }
}
```

O autor do código diz: *“Está tudo certo com o DIP: a classe depende de uma interface e recebe tudo pelo construtor.”*

Agora a coordenação quer que o aviso possa ser enviado por **WhatsApp**.

**Responda:**
1. Há **injeção** de dependência nesse código? Há **inversão** de dependência? Justifique a diferença.
2. Imagine uma classe `ClienteWhatsApp implements ClienteSmtp`. O que ela faria com `conectar`, `desconectar` e com os parâmetros de `enviarMime`? Qual dos cuidados no uso de DIP isso revela?
3. Um colega sugere criar também a interface `ICalculadoraDeMedia`, “para seguir o DIP à risca”. Você concorda? Em que situação essa interface passaria a fazer sentido?
4. Refatore o código para que `AvisoDeMedia` funcione com e-mail ou WhatsApp sem precisar ser editada, e escreva o Composition Root.
5. Escreva um *fake* e use-o para mostrar, sem acessar a rede, que um aluno com média 5,0 é avisado e um com média 8,0 não é.

---
 
