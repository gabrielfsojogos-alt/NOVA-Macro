# NOVA MACRO Universal v0.1

Aplicativo Windows x64 independente, em C# / WPF / .NET 8, com OpenCV. Não usa arquivos, memória, cookies ou APIs internas dos launchers. Não inclui o jogo nem faz login. Use apenas onde a automação for permitida.

## Compilação pelo GitHub Actions
Abra Actions > Compilar NOVA Macro. Baixe o artifact NOVA-Macro-Windows-x64 após uma compilação bem-sucedida. Extraia também o ZIP interno e execute NOVA-Macro.exe mantendo os demais arquivos ao lado. O runtime .NET acompanha o programa.

## Uso
1. Abra o jogo e selecione sua janela no NOVA Macro.
2. Escolha um perfil e grave os cliques. F8 interrompe a gravação ou execução.
3. Revise os passos, adicione referências visuais se necessário e salve.
4. Inicie sem repetição para testar. Na captura visível, selecione o jogo nos próximos 3 segundos.
5. Para testar segundo plano, desmarque captura de tela visível e marque cliques em segundo plano. O método PrintWindow e mensagens Win32 pode falhar com Flash/AIR. Janelas minimizadas não são suportadas.

## Limitações
Perfis Mina, Planos, Missão de ciclos e Personalizado inicialmente vazios. Não são bots prontos. Grava cliques e intervalos, não teclado nem arrastes. Correspondência visual heurística; pode falhar ou selecionar elementos semelhantes. Não há OCR ou execução simultânea de múltiplas contas. Perfis locais em %LOCALAPPDATA%/NOVA-Macro/Macros. Não grave telas de login. Teste antes de repetir.

A compatibilidade e o funcionamento real em Windows precisam ser validados.
