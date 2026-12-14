# Lista de Exercícios — ISP (Princípio da Segregação de Interfaces)

**Disciplina:** Métodos Avançados de Programação (MAP) — UEPB  
**Professora:** Luciana de Queiroz Leal Gomes  
**Monitores:** Allan Guilherme, João Victor, Luíz Inacio  

**Instruções:**
- Os códigos estão em Java
- Tente resolver cada questão antes de consultar o [gabarito](Gabarito_Lista_ISP.md)

---

### Questão 1 - [título]
**Tópico:** [ ] · **Autor:** [ ]

<!-- enunciado -->

---

### Questão 2 - [título]
**Tópico:** [ ] · **Autor:** [ ]

<!-- enunciado -->

---

### Questão 3 - Quem atende na monitoria?
**Tópicos:** Interface inchada, relação com o LSP, segregação por cliente e excesso de interfaces · **Autor:** João Victor

**Nível:** intermediário

<details>
<summary><b>O que estudar antes de resolver</b></summary>

Seções do [material de apoio](ISP_Material_de_apoio.pdf):

- **Exemplo 2 (impressora multifuncional):** métodos que uma classe é obrigada a ter.
- **Exemplo 3 (o problema também é do cliente):** como desenhar a interface a partir de quem usa.
- **Relação com outros princípios:** o que liga o ISP ao LSP.
- **Cuidados (o que costuma confundir):** releia os quatro.

**Dica:** antes de criar as interfaces, liste o que cada **cliente** do código chama.

</details>

O sistema da monitoria tem três tipos de usuário (aluno, monitor e coordenador), e todos implementam a mesma interface:

```java
public interface UsuarioDaMonitoria {
    String getNome();
    void pedirAjuda(String duvida);
    void assumirPedido(String duvida);
    void concluirPedido(String duvida);
    void gerarRelatorio();
}

public class Aluno implements UsuarioDaMonitoria {
    private final String nome;

    public Aluno(String nome) { this.nome = nome; }

    public String getNome() { return nome; }
    public void pedirAjuda(String duvida) { System.out.println(nome + " pediu ajuda: " + duvida); }
    public void assumirPedido(String duvida) { throw new UnsupportedOperationException(); }
    public void concluirPedido(String duvida) { throw new UnsupportedOperationException(); }
    public void gerarRelatorio() { }
}

//monitor também cursa disciplinas, então também pode pedir ajuda
public class Monitor implements UsuarioDaMonitoria {
    private final String nome;

    public Monitor(String nome) { this.nome = nome; }

    public String getNome() { return nome; }
    public void pedirAjuda(String duvida) { System.out.println(nome + " pediu ajuda: " + duvida); }
    public void assumirPedido(String duvida) { System.out.println(nome + " assumiu: " + duvida); }
    public void concluirPedido(String duvida) { System.out.println(nome + " concluiu: " + duvida); }
    public void gerarRelatorio() { }
}

public class Coordenador implements UsuarioDaMonitoria {
    private final String nome;

    public Coordenador(String nome) { this.nome = nome; }

    public String getNome() { return nome; }
    public void pedirAjuda(String duvida) { throw new UnsupportedOperationException(); }
    public void assumirPedido(String duvida) { throw new UnsupportedOperationException(); }
    public void concluirPedido(String duvida) { throw new UnsupportedOperationException(); }
    public void gerarRelatorio() { System.out.println("Relatório gerado por " + nome); }
}

public class Distribuidor {
    public void distribuir(List<UsuarioDaMonitoria> equipe, List<String> duvidas) {
        for (int i = 0; i < duvidas.size(); i++) {
            equipe.get(i % equipe.size()).assumirPedido(duvidas.get(i));
        }
    }
}

public class Main {
    public static void main(String[] args) {
        new Distribuidor().distribuir(
            List.of(new Monitor("Luan Santana"), new Coordenador("Soso careca")),
            List.of("Herança", "Interfaces", "Generics"));
    }
}
```

**Responda:**
1. O que acontece quando o programa é executado? Quantas dúvidas são assumidas?
2. Quais métodos cada classe é obrigada a implementar sem que façam sentido para ela? Qual outro princípio SOLID isso acaba violando no `Distribuidor`?
3. Um colega sugere manter a interface única e transformar os métodos problemáticos em métodos `default` que lançam `UnsupportedOperationException`. Isso resolve o problema?
4. Refatore o código aplicando ISP. Depois da refatoração, o que acontece se alguém tentar passar um `Coordenador` para o `Distribuidor`?
5. Outro colega propõe uma interface para cada método, separando inclusive `assumirPedido` de `concluirPedido`. Você concorda?

---
