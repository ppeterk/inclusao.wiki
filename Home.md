import java.io.*;
import java.util.*;


public class inclusao {

	
	
	public static class Cliente {
		public char ativo;
		public int codCliente;
		public String nomeCliente;
		public float valorCompra;
		public int anoPrimeiraCompra;
		public boolean emDia;
	}

	public static void main(String[] args) {
		Cliente cliente = new Cliente();
		RandomAccessFile arquivo;
		Scanner leia = new Scanner(System.in);
		boolean encontrou;
		int codClienteChave = 0;
		char confirmacao;
		boolean valido;
		char emDiaChar;
		do {
			do { // consistir a chave primária
				do { // consistir o código do cliente
					valido = true;
					try {
						System.out
								.println(" ***************  INCLUSAO DE CLIENTES  ***************** ");
						System.out
								.print("Digite o Código do Cliente (0 para encerrar): ");
						codClienteChave = leia.nextInt();
						if (codClienteChave < 0) {
							System.out
									.println("Código inválido! digite valor positivo");
							valido = false;
						}
					} catch (InputMismatchException e) {
						System.out
								.println("Código inválido! digite apenas números");
						valido = false;
					}
					leia.nextLine();
				} while (!valido);

				if (codClienteChave == 0) {
					break;
				}
				encontrou = false;
				try {
					arquivo = new RandomAccessFile("CLIENTE.DAT", "rw");
					while (true) {
						cliente.ativo = arquivo.readChar();
						cliente.codCliente = arquivo.readInt();
						cliente.nomeCliente = arquivo.readUTF();
						cliente.valorCompra = arquivo.readFloat();
						cliente.anoPrimeiraCompra = arquivo.readInt();
						cliente.emDia = arquivo.readBoolean();
						if (codClienteChave == cliente.codCliente
								&& cliente.ativo == 'S') {
							System.out
									.println("Cliente já cadastrado, digite outro valor\n");
							encontrou = true;
							break;
						}
					}
					arquivo.close();
				} catch (EOFException e) {
					encontrou = false;
				} catch (IOException e) {
					System.out
							.println("Erro na abertura do arquivo - programa será finalizado");
					System.exit(0);
				}
			} while (encontrou);

			if (codClienteChave == 0) {
				System.out
						.println("\n ************  PROGRAMA ENCERRADO  ************** \n");
				break;
			}
			cliente.ativo = 'S';
			cliente.codCliente = codClienteChave;
			do {
				System.out.print("Digite o nome do cliente.......: ");
				cliente.nomeCliente = leia.nextLine();
				if (cliente.nomeCliente.length() < 10) {
					System.out
							.println("Nome inválido, digite mínimo 10 caracteres");
				}
			} while (cliente.nomeCliente.length() < 10);

			do {
				System.out.print("Digite o valor da compra.......: ");
				cliente.valorCompra = leia.nextFloat();
				if (cliente.valorCompra < 0) {
					System.out.println("Valor inválido, digite acima de zero");
				}
			} while (cliente.valorCompra < 0);

			do {
				System.out.print("Digite o ano da primeira compra: ");
				cliente.anoPrimeiraCompra = leia.nextInt();
				if (cliente.anoPrimeiraCompra > 2013) {
					System.out.println("Ano inválido, digite até 2013");
				}
			} while (cliente.anoPrimeiraCompra > 2013);

			do {
				System.out.print("O cliente está em dia (S/N)....: ");
				emDiaChar = leia.next().charAt(0);
				emDiaChar = Character.toUpperCase(emDiaChar);
				if (emDiaChar != 'S' && emDiaChar != 'N') {
					System.out.println("Valor inválido, digite S ou N");
				}
			} while (emDiaChar != 'S' && emDiaChar != 'N');
			if (emDiaChar == 'S') {
				cliente.emDia = true;
			} else {
				cliente.emDia = false;
			}

			do {
				System.out.print("\nConfirma a gravação dos dados (S/N) ? ");
				confirmacao = leia.next().charAt(0);
				confirmacao = Character.toUpperCase(confirmacao);
				if (confirmacao == 'S') {
					try {
						arquivo = new RandomAccessFile("CLIENTE.DAT", "rw");
						arquivo.seek(arquivo.length()); // posiciona no final do
														// arquivo (EOF)
						arquivo.writeChar(cliente.ativo);
						arquivo.writeInt(cliente.codCliente);
						arquivo.writeUTF(cliente.nomeCliente);
						arquivo.writeFloat(cliente.valorCompra);
						arquivo.writeInt(cliente.anoPrimeiraCompra);
						arquivo.writeBoolean(cliente.emDia);
						arquivo.close();
						System.out.println("Dados gravados com sucesso !\n");
					} catch (IOException e) {
						System.out
								.println("Erro na gravaçao do registro - programa será finalizado");
						System.exit(0);
					}
				}
			} while (confirmacao != 'S' && confirmacao != 'N');
			leia.nextLine();
		} while (cliente.codCliente != 0);
		leia.close();
	}

}

