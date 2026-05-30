# Singleton (Одиночка)

**Вкратце**: Шаблон позволяет удостовериться, что создаваемый объект — единственный в своём классе.
**Аналогия**: У страны может быть только один президент. Он должен действовать, когда того требуют обстоятельства и долг. В данном случае президент — одиночка.

>Шаблон «Одиночка» позволяет ограничивать создание класса единственным объектом. Это удобно, когда для координации действий в рамках системы требуется, чтобы объект был единственным в своём классе.

**Минусы шаблона:** вносит в приложение глобальное состояние, так что изменение в одном месте может повлиять на все остальные случаи использования, может быть сложным в отладке.
Делает код сильно связанным `(tightly coupled)`, а создание прототипа `(mocking)` «Одиночки» может быть затруднено.

# Singleton

**Resumidamente**: Este padrão garante que o objeto criado seja o único de sua classe.

**Analogia**: Um país só pode ter um presidente. Ele deve agir quando as circunstâncias e o dever o exigirem. Nesse caso, o presidente é um singleton.

>O padrão Singleton permite restringir a criação de uma classe a um único objeto. Isso é útil quando a coordenação de ações dentro de um sistema exige que um objeto seja único em sua classe.

**Desvantagens do padrão:** Introduz um estado global na aplicação, de modo que uma alteração em um local pode afetar todos os outros casos de uso e pode ser difícil de depurar.

Torna o código fortemente acoplado e simular um Singleton pode ser difícil.