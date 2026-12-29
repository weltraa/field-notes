<a id="readme-top"></a>

## Inheritance and composition

Two objects can answer the same call in different ways. This is
**polymorphism**. We can make a checkout work with several price
rules without requiring the rules to share a parent class.

### Giving an object a collaborator

```python
class Regular:
    def total(self, cents):
        return cents


class Coupon:
    def __init__(self, discount):
        self.discount = discount

    def total(self, cents):
        return max(0, cents - self.discount)


class Checkout:
    def __init__(self, rule):
        self.rule = rule

    def charge(self, prices):
        return self.rule.total(sum(prices))


prices = [250, 50]
print(Checkout(Regular()).charge(prices))  # => 300
print(Checkout(Coupon(40)).charge(prices))  # => 260
```

`Checkout` **has a** rule. It delegates the calculation to that
object. This is **composition**. We can swap the rule independently
of the checkout or pass a simple callable when one operation is
enough. A [protocol](./30-abstract-base-classes-and-protocols.md) can describe what a rule must supply.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Extending a class

```python
class Receipt:
    def heading(self):
        return "Order"


class GiftReceipt(Receipt):
    def heading(self):
        return f"Gift {super().heading()}"


gift = GiftReceipt()
print(gift.heading())  # => Gift Order
print(isinstance(gift, Receipt))  # => True
print(issubclass(GiftReceipt, Receipt))  # => True
```

`GiftReceipt` **is a** receipt. It overrides one method and
uses `super` to extend the inherited behavior. A caller expecting
a `Receipt` should still be able to call `heading()` and receive
a string. Requiring an extra argument in the override would break
that promise.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Method resolution order

Consider a receipt that adds both a border and a date. Both
classes derive from the same base.

```python
class Plain:
    def label(self):
        return "tea"


class Border(Plain):
    def label(self):
        return f"[{super().label()}]"


class Dated(Plain):
    def label(self):
        return f"Mon {super().label()}"


class Ticket(Border, Dated):
    pass


print([c.__name__ for c in Ticket.__mro__])
# => ['Ticket', 'Border', 'Dated', 'Plain', 'object']
print(Ticket().label())  # => [Mon tea]
print(Border().label())  # => [tea]
```

The **method resolution order** (MRO) tells us where to look for
a class attribute. `super()` in `Border.label` continues after
`Border` in the receiver's MRO. For a ticket the next class is
`Dated`. For a plain border it's `Plain`.

<details>
<summary><strong>Under the hood</strong> · Why does Python visit the common base just once?</summary>

Ordinary classes use **C3 linearization**. Merge the base classes'
own orders and the direct base list. Take the first head that
doesn't occur in any other list's tail, remove it from the heads
and repeat. After `Border`, `Plain` must wait because it still
follows `Dated` in another list. Inconsistent orders prevent class
creation and raise `TypeError`.

Keep signatures compatible and let each cooperating override call
`super` once. Calling `Plain.label(self)` directly would skip
`Dated`. For instance attributes and properties, the
[lookup rules](./25-attribute-lookup-and-descriptors.md) also decide which value takes priority.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [22. Classes and instances](./22-classes-and-instances.md) · [Contents](./README.md#contents) · [24. Special methods](./24-special-methods.md) →
