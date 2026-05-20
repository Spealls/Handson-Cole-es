import java.util.ArrayList;
import java.util.HashMap;
import java.util.LinkedList;
import java.util.Scanner;

class Livro {
    String titulo;
    String autor;
    boolean disponivel;

    public Livro(String titulo, String autor) {
        this.titulo = titulo;
        this.autor = autor;
        this.disponivel = true;
    }
}

class Pedido {
    String cliente;
    String nomePedido;
    double valor;
    String status;

    public Pedido(String cliente, String nomePedido, double valor) {
        this.cliente = cliente;
        this.nomePedido = nomePedido;
        this.valor = valor;
        this.status = "PREPARANDO";
    }
}

public class MenuExercicios {

    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args) {

        int opcao;

        do {

            System.out.println("\n========= MENU PRINCIPAL =========");
            System.out.println("1 - Exercício Lista de Compras");
            System.out.println("2 - Exercício Média de Notas");
            System.out.println("3 - Exercício Presença de Alunos");
            System.out.println("4 - Exercício Cadastro de Alunos");
            System.out.println("5 - Exercício Fila de Clientes");
            System.out.println("6 - Exercício Biblioteca");
            System.out.println("7 - Exercício Lanchonete");
            System.out.println("0 - Sair");

            System.out.print("Escolha: ");
            opcao = sc.nextInt();
            sc.nextLine();

            switch (opcao) {

                case 1:
                    exercicio1();
                    break;

                case 2:
                    exercicio2();
                    break;

                case 3:
                    exercicio3();
                    break;

                case 4:
                    exercicio4();
                    break;

                case 5:
                    exercicio5();
                    break;

                case 6:
                    exercicio6();
                    break;

                case 7:
                    exercicio7();
                    break;

                case 0:
                    System.out.println("Programa encerrado.");
                    break;

                default:
                    System.out.println("Opção inválida.");
            }

        } while (opcao != 0);
    }

    // EXERCÍCIO 1
    public static void exercicio1() {

        ArrayList<String> produtos = new ArrayList<>();

        produtos.add("Arroz");
        produtos.add("Feijão");
        produtos.add("Leite");
        produtos.add("Macarrão");
        produtos.add("Café");

        System.out.println("\nLISTA DE COMPRAS");

        for (String produto : produtos) {
            System.out.println(produto);
        }

        System.out.println("Quantidade total: " + produtos.size());
    }

    // EXERCÍCIO 2
    public static void exercicio2() {

        ArrayList<Double> notas = new ArrayList<>();

        notas.add(8.0);
        notas.add(7.5);
        notas.add(9.0);
        notas.add(6.5);

        double soma = 0;

        for (double nota : notas) {
            soma += nota;
        }

        double media = soma / notas.size();

        System.out.println("\nNOTAS");

        for (double nota : notas) {
            System.out.println(nota);
        }

        System.out.println("Média: " + media);

        if (media >= 7) {
            System.out.println("Aluno aprovado.");
        } else {
            System.out.println("Aluno reprovado.");
        }
    }

    // EXERCÍCIO 3
    public static void exercicio3() {

        HashMap<String, Boolean> alunos = new HashMap<>();

        alunos.put("João", true);
        alunos.put("Maria", false);
        alunos.put("Carlos", true);
        alunos.put("Ana", true);

        int presentes = 0;

        System.out.println("\nPRESENÇA");

        for (String nome : alunos.keySet()) {

            boolean presenca = alunos.get(nome);

            System.out.println(nome + " -> " + presenca);

            if (presenca) {
                presentes++;
            }
        }

        System.out.println("Presentes: " + presentes);
    }

    // EXERCÍCIO 4
    public static void exercicio4() {

        HashMap<Integer, String> alunos = new HashMap<>();

        alunos.put(1001, "João");
        alunos.put(1002, "Maria");
        alunos.put(1003, "Carlos");

        System.out.println("\nBUSCA MATRÍCULA 1002");
        System.out.println(alunos.get(1002));

        alunos.remove(1001);

        System.out.println("\nALUNOS CADASTRADOS");

        for (Integer matricula : alunos.keySet()) {

            System.out.println(
                    matricula + " - " + alunos.get(matricula)
            );
        }
    }

    // EXERCÍCIO 5
    public static void exercicio5() {

        LinkedList<String> fila = new LinkedList<>();

        fila.add("João");
        fila.add("Maria");
        fila.add("Carlos");
        fila.add("Ana");

        System.out.println("\nPróximo cliente:");
        System.out.println(fila.peek());

        System.out.println("\nAtendendo:");
        System.out.println(fila.poll());
        System.out.println(fila.poll());

        System.out.println("\nFila atualizada:");

        for (String cliente : fila) {
            System.out.println(cliente);
        }
    }

    // EXERCÍCIO 6
    public static void exercicio6() {

        ArrayList<Livro> livros = new ArrayList<>();

        int op;

        do {

            System.out.println("\n===== BIBLIOTECA =====");
            System.out.println("1 - Cadastrar livro");
            System.out.println("2 - Listar livros");
            System.out.println("3 - Emprestar livro");
            System.out.println("4 - Devolver livro");
            System.out.println("0 - Voltar");

            op = sc.nextInt();
            sc.nextLine();

            switch (op) {

                case 1:

                    System.out.print("Título: ");
                    String titulo = sc.nextLine();

                    System.out.print("Autor: ");
                    String autor = sc.nextLine();

                    livros.add(new Livro(titulo, autor));

                    System.out.println("Livro cadastrado.");
                    break;

                case 2:

                    for (Livro l : livros) {

                        System.out.println(
                                l.titulo +
                                        " | " +
                                        l.autor +
                                        " | Disponível: " +
                                        l.disponivel
                        );
                    }

                    break;

                case 3:

                    System.out.print("Livro para empréstimo: ");
                    String emp = sc.nextLine();

                    for (Livro l : livros) {

                        if (l.titulo.equalsIgnoreCase(emp)) {

                            if (l.disponivel) {

                                l.disponivel = false;
                                System.out.println("Livro emprestado.");

                            } else {

                                System.out.println("Livro indisponível.");
                            }
                        }
                    }

                    break;

                case 4:

                    System.out.print("Livro para devolução: ");
                    String dev = sc.nextLine();

                    for (Livro l : livros) {

                        if (l.titulo.equalsIgnoreCase(dev)) {

                            l.disponivel = true;
                            System.out.println("Livro devolvido.");
                        }
                    }

                    break;
            }

        } while (op != 0);
    }

    // EXERCÍCIO 7
    public static void exercicio7() {

        ArrayList<Pedido> pedidos = new ArrayList<>();

        int op;

        do {

            System.out.println("\n===== LANCHONETE =====");
            System.out.println("1 - Cadastrar pedido");
            System.out.println("2 - Listar pedidos");
            System.out.println("3 - Atualizar status");
            System.out.println("4 - Valor total");
            System.out.println("0 - Voltar");

            op = sc.nextInt();
            sc.nextLine();

            switch (op) {

                case 1:

                    System.out.print("Cliente: ");
                    String cliente = sc.nextLine();

                    System.out.print("Pedido: ");
                    String pedido = sc.nextLine();

                    System.out.print("Valor: ");
                    double valor = sc.nextDouble();

                    pedidos.add(
                            new Pedido(cliente, pedido, valor)
                    );

                    System.out.println("Pedido cadastrado.");
                    break;

                case 2:

                    for (Pedido p : pedidos) {

                        System.out.println(
                                p.cliente +
                                        " | " +
                                        p.nomePedido +
                                        " | R$" +
                                        p.valor +
                                        " | " +
                                        p.status
                        );
                    }

                    break;

                case 3:

                    System.out.print("Nome do pedido: ");
                    String busca = sc.nextLine();

                    for (Pedido p : pedidos) {

                        if (p.nomePedido.equalsIgnoreCase(busca)) {

                            System.out.println("1 - PREPARANDO");
                            System.out.println("2 - PRONTO");
                            System.out.println("3 - FINALIZADO");

                            int status = sc.nextInt();

                            switch (status) {

                                case 1:
                                    p.status = "PREPARANDO";
                                    break;

                                case 2:
                                    p.status = "PRONTO";
                                    break;

                                case 3:
                                    p.status = "FINALIZADO";
                                    break;
                            }

                            System.out.println("Status atualizado.");
                        }
                    }

                    break;

                case 4:

                    double total = 0;

                    for (Pedido p : pedidos) {
                        total += p.valor;
                    }

                    System.out.println("Valor total: R$" + total);
                    break;
            }

        } while (op != 0);
    }
}
