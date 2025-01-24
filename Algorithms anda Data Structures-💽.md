# Data Structures
A data structure is a way to organize, manage, and store data so it can be accessed and used efficiently. Different data structures are designed to handle different types of data or operations efficiently.
Each data structure has:
1 - Storage Mechanism: Defines how the data is stored in memory (e.g., as a list, tree, graph, etc.);
2 - Operations: Specifies what can be done with the data, such as adding, removing, updating, or searching for elements;
3 - Efficiency: The choice of a data structure affects the speed and emory usage of operation.

## Linear Data Structures
Data is arranged sequentially

### Array
A collection of elements stored in contiguous memory location. Each element can be accessed by an index.
- <b>Key Properties:</b> 
  - Fixed size;
  - Fast access O(1) using indices;
  - Slow insertion/deletion O(n).
- <b>Use Cases:</b>
  - Storing data where the size is known beforehand;
  - Accessing elements directly by index (e.g., images, lookup tables).

### Linked Lists
A sequence of nodes where each node contains data and reference (or pointer) to the next node.
- <b>Types:</b>
  - Singly Linked List: Each node points to the next node.
  - Doubly Linked List: Each node points to both the next and previous nodes.
- <b>Key Properties:</b> 
  - Dynamic size
  - Efficient insertion/deletion O(1) if the pointer to the target node is available
  - Slower traversal O(n) compared to arrays

### Stacks
A LIFO (last in, first out) data structure. The last element added is the first one to be removed.
- <b>Key Operations:</b>
  - push: Add an element to the top.
  - pop: Remove the top element.
  - peek: View the top element without removing it.
- <b>Time Complexity:</b> O(1) for push and pop. 

### Queues
A FIFO (first in, first out) data structure. The first element added is the first one to be removed.
- <b>Types:</b>
  - Regular Queue: Elements are added at the rear and removed from the front.
  - Priority Queue: Elements are dequeued based on priority, not order
- <b>Key Operations:</b>
  - enqueue: Add an element to the rear.
  - dequeue: Remove an element from the front.
- <b>Time Complexity:</b> O(1) for enqueue and dequeue. 

### Hash tables (Hash Maps)
A data structure that maps keys to values using a hash function.
- <b>Key Properties:</b>
  - Fast lookups, insertions, deletions (average O(1)).
  - Collisions (when two keys hash to the same value) are handled using techniques like chaining or open addressing.

### Trees
A hierarchical data structure consisting of nodes, where each node has a value and references to its child nodes.
- <b>Types:</b>
  - <b>Binary Tree:</b> Each node has at most two children.
  - <b>Binary Search Tree (BST):</b> A binary tree where the left child is less than the parent, and the right child is greater.
  - <b>AVL Tree, Red-Black Tree:</b> Self-balancing binary search trees.
  - <b>Heaps:</b> Trees used to implement priority queues.
- <b>Key Properties:</b
  - Dynamic structure.
  - Efficient search O(log n) in balanced trees





Plano de Estudos para 5 Dias
Objetivo:
Revisar conceitos essenciais rapidamente.
Praticar problemas mais frequentes no estilo do teste.
Simular provas reais para ganhar confiança.
Duração diária: 4 a 6 horas (se precisar adaptar o tempo, me avise).

🔥 Dia 1 – Estruturas de Dados e Problemas Básicos
Foco: Revisão rápida de estruturas essenciais + prática de problemas fáceis.

1️⃣ Teoria Rápida (1h - 1h30)
Arrays e Strings → Manipulação básica, buscas, ordenação.
HashMap e HashSet → Frequência de elementos, busca rápida.
Pilha e Fila → Uso comum em problemas clássicos.
2️⃣ Prática (3h - 4h)
✅ Arrays e Strings:
🔹 Two Sum
🔹 Best Time to Buy and Sell Stock
🔹 Valid Anagram

✅ HashMap e HashSet:
🔹 Contains Duplicate
🔹 Group Anagrams

✅ Pilha e Fila:
🔹 Valid Parentheses
🔹 Min Stack

🎯 Meta: Resolver pelo menos 7 problemas fáceis no LeetCode.

🔥 Dia 2 – Algoritmos de Ordenação, Busca Binária e Recursão
Foco: Ordenação eficiente, busca rápida e recursão para problemas matemáticos.

1️⃣ Teoria Rápida (1h - 1h30)
QuickSort e MergeSort (revisão básica).
Busca Binária → Quando usar e como implementar.
Recursão e Backtracking → Exemplo clássico.
2️⃣ Prática (3h - 4h)
✅ Busca Binária:
🔹 Binary Search
🔹 Find First and Last Position of Element in Sorted Array

✅ Recursão:
🔹 Climbing Stairs
🔹 Subset Sum

✅ Ordenação e Arrays:
🔹 Kth Largest Element in an Array

🎯 Meta: Resolver pelo menos 6 problemas e entender bem busca binária.

🔥 Dia 3 – Árvores e Grafos (Essencial para Empresas Grandes)
Foco: Problemas comuns envolvendo árvores binárias e busca em grafos.

1️⃣ Teoria Rápida (1h - 1h30)
Árvore Binária vs Árvore de Busca Binária.
Algoritmos DFS e BFS → Como aplicá-los.
2️⃣ Prática (3h - 4h)
✅ Árvores:
🔹 Invert Binary Tree
🔹 Lowest Common Ancestor of a Binary Tree

✅ Grafos - BFS/DFS:
🔹 Number of Islands
🔹 Course Schedule

🎯 Meta: Resolver pelo menos 4 problemas médios e dominar DFS/BFS.

🔥 Dia 4 – Programação Dinâmica e Técnicas de Otimização
Foco: Problemas que exigem armazenar resultados intermediários para eficiência.

1️⃣ Teoria Rápida (1h - 1h30)
Conceito de Overlapping Subproblems e Optimal Substructure.
Memorização vs. Tabulação.
2️⃣ Prática (3h - 4h)
✅ Fibonacci Top-Down e Bottom-Up:
🔹 Climbing Stairs

✅ Problemas Clássicos:
🔹 House Robber
🔹 Longest Increasing Subsequence
🔹 Coin Change

🎯 Meta: Resolver pelo menos 5 problemas médios.

🔥 Dia 5 – Simulação de Teste Real e Revisão Final
Foco: Resolver problemas cronometrados no formato do teste.

1️⃣ Simulação (2h - 3h)
Escolha 3 problemas médios no LeetCode Contest Mode.
Configure um timer de 90 minutos e resolva como se fosse o teste.
2️⃣ Revisão de Conceitos (2h - 3h)
Refaça problemas que errou nos dias anteriores.
Leia explicações de soluções eficientes no LeetCode Discuss.
Foque em otimizar código e praticar explicação em voz alta.
Dicas Finais para o Dia do Teste
✅ Gerencie o tempo: Resolva primeiro os problemas fáceis, depois os médios.
✅ Leia com atenção: Entenda bem o enunciado antes de começar a programar.
✅ Use casos de teste: Sempre verifique com inputs diferentes.
✅ Explique a abordagem: Se for um teste ao vivo, explique sua lógica claramente.
✅ Fique calmo: Se travar em um problema, passe para o próximo e volte depois.
  