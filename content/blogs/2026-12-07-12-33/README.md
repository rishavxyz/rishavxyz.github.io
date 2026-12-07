# I built a Lambda Calculus interpreter


I built an untyped Lambda Calculus interpreter in TypeScript with Bun — complete with a CLI and an interactive [web playground](https://rishavxyz.github.io/lambdac/). I wanted to understand every step of turning a raw lambda term into its normal form without relying on parser generators or scattering `null` checks and `try/catch` blocks everywhere.

In this post, I walk through how I put it together: tokenizing expressions, resolving Lambda Calculus grammar ambiguities in a recursive-descent parser, running lazy normal-order $\beta$-reduction, and using `Maybe` and `Either` monads to keep the pipeline clean and safe.

## 1. Tokenization (Lexing)

Before we can understand any lambda expression, we have to turn a raw string like `(λx. λy. x) M N` into a flat stream of tokens.

Lambda Calculus has a tiny vocabulary, so the lexer only needs five token kinds:
- `lparen` (`(`) and `rparen` (`)`)
- `lambda` (`\` or `λ`)
- `dot` (`.` or `•`)
- `var` (identifiers)

To make typing expressions comfortable, I mapped both ASCII (`\`, `.`) and Unicode (`λ`, `•`) characters to the same token kinds. For identifiers, I accepted Unicode letters, digits, `_`, and `'` (primes)—which becomes important later when $\alpha$-renaming produces fresh names like `y'`.

The lexer walks the input character by character, skips whitespace, and emits a `Maybe<Token>`: `Just(token)` when a token is found, or `Nothing` at end-of-input.

---

## 2. How Lambda Calculus Is Parsed

On paper, Lambda Calculus looks deceptively simple—just variables, functions, and applications:

$$e ::= x \mid \lambda x.\; e \mid e\; e$$

If you try to write a naive parser straight from that rule, you immediately hit two ambiguities:

1. **Where does a `λ` body end?** In `λx. x y`, does it mean `(λx. x) y` or `λx. (x y)`? By convention, abstraction extends **as far to the right as possible**, so `λx. x y` is `λx. (x y)`.
2. **Which way does application group?** In `M N P`, does it mean `M (N P)` or `(M N) P`? Application is **left-associative**, so `M N P` must parse as `(M N) P`.

To encode both rules cleanly in a recursive-descent parser without backtracking, I split the grammar into three precedence levels:

```text
term := λ var . term | app
app  := atom atom*
atom := ( term ) | var
```

- **`atom`** handles parentheses `( term )` and variables `var`.
- **`app`** parses one `atom`, then loops while the next token can start another `atom` (`(` or `var`), folding left into `app(lhs, rhs)`. That single loop guarantees left-associativity.
- **`term`** checks for `λ`: if present, it consumes the parameter, `.`, and recursively calls `term()` for the body (making `λ` extend all the way to the right). Otherwise, it falls through to `app()`.

At the top level, `parse()` runs `term()` and checks that we reached the end of the token stream, producing an AST made of three node shapes: `var`, `fun`, and `app`.

---

## 3. Evaluation: Normal-Order $\beta$-Reduction

Once we have an AST, evaluating a Lambda Calculus term means repeatedly applying **$\beta$-reduction**:

$$(\lambda x.\; M)\; N \;\to_\beta\; M[x := N]$$

I chose **normal-order reduction** (leftmost-outermost redex first, including inside `λ` bodies) for two reasons:
1. **Church encodings simplify completely:** Expressions like `SUCC 1` or `AND TRUE FALSE` reduce inside their `λ` bodies all the way down to clean normal forms.
2. **It terminates whenever possible:** If a term has a normal form, normal-order is guaranteed to find it—even when an unused argument diverges (for example, `(λx. λy. x) I ((λx. x x) (λx. x x))` drops the infinite loop and reduces to `I`).

### Capture-Avoiding Substitution and $\alpha$-Renaming

The trickiest part of substitution is **variable capture**. Consider `(λx. λy. x) y`. If we naively replace `x` with `y`, we get `λy. y`, turning a free `y` into a bound variable!

To prevent this, before substituting `value` into `λparam. body`:
- If `param === target`, `target` is shadowed, so we leave the function untouched.
- If `param` is **not** in the free variables of `value`, we safely substitute into `body`.
- Otherwise, we **$\alpha$-rename** `param` to a fresh primed name (`y'`, `y''`, ...) that does not collide with free variables in `body` or `value`, and then perform the substitution.

### Lazy Steps with a Generator

Rather than computing every reduction upfront and returning a giant array, I made the step tracer a JavaScript generator (`*steps()`). Calling `.next()` computes one $\beta$-reduction at a time, yielding both the new AST and a substitution note (including any $\alpha$-renames).

Because untyped Lambda Calculus is Turing-complete, terms like $\Omega = (\lambda x.\; x\; x)(\lambda x.\; x\; x)$ never terminate. Wrapping the generator in a `maxSteps` guard lets both the CLI and the browser UI stream steps lazily and stop safely with an error instead of freezing.

---

## 4. Leveraging Monadic Functions

In TypeScript, parsers and evaluators easily turn into nested `if (x === null)` checks and `try/catch` blocks. Instead, I built two tiny algebraic types—`Maybe<A>` (`Just` | `Nothing`) and `Either<L, R>` (`Left` | `Right`)—along with `bind`, `fmap`, `either`, `any`, and `orElse`.

### `Maybe` in the Lexer and Stepper

When reading the next token, `this.peek()` returns `Maybe<string>`. Using `bind`, I only run the tokenizing logic if a character actually exists—no `undefined` checks needed:

```ts
return bind(this.peek(), (char) => {
  const sym = symbols[char]

  if (sym) {
    this.advance()
    return Just (this.createToken(sym))
  }
  if (isvar(char)) {
    const start = this.pos
    this.skip(isvar)
    return Just (this.createToken('var', this.text.slice(start, this.pos)))
  }

  throw SyntaxError(`Unexpected character:${this.row}:${this.col}: '${char}' at line ${this.row}`)
})
```

The evaluator's `step()` uses `fmap` and `orElse` on `Maybe<EvalStep>` to express normal-order priority declaratively: try stepping the left-hand side of an application; if that yields `Nothing`, fall back to stepping the right-hand side:

```ts
return orElse(
  fmap (this.step(expr.lhs), ({ expr: lhs, note }) => ({
    expr: createApp(lhs, expr.rhs),
    note,
  })),
  () => fmap (this.step(expr.rhs), ({ expr: rhs, note }) => ({
    expr: createApp(expr.lhs, rhs),
    note,
  })),
)
```

### `Either` in the Parser and Pipeline

While `Maybe` models absence, `Either<L, R>` models failure with a reason. In the parser, `consume()` returns `Either<ParseError, Token>`. Chaining `bind` and `fmap` lets `parseTerm()` read like the grammar itself—if any step returns `Left(ParseError)`, the rest of the chain short-circuits automatically:

```ts
if (any (token => token.is('lambda'), this.peek())) {
  this.advance()
  return bind (this.consume('var'), param =>
         bind (this.consume('dot'), ____  =>
         fmap (this.parseTerm(),    body  =>
         createFun(param.name, body))))
}
return this.parseApp()
```

Finally, at the top level, I chain parsing directly into evaluation with `bind` and handle both `ParseError` and step-limit errors in a single `either()` call:

```ts
const evaluated = bind<ParseError | string, Expr, Expr>(
  ast,
  expr => quiet
    ? new EvalExpr(expr).eval()
    : printer.printSteps(expr, new EvalExpr(expr).steps()),
)
either(fail, expr => { if (quiet) printer.printResult(expr) }, evaluated)
```

---

## Wrapping Up

Separating the interpreter into a pure pipeline—lexing with `Maybe`, parsing with `Either`, and lazy normal-order reduction with a generator—meant the exact same core logic could power both the standalone CLI and the static Lit web playground without rewriting a single rule.