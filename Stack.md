## Structure and operations
A stack is a linear list for which all insertions and deletions (and accesses) are made at one end of the list. 

We _push_ item onto top of a stack, or _pop_ item off. 

Stack features the so called last-in-first-out ("LIFO") behaviour. This is demonstrated by the following snapshot.

    Stack stack = factory.newStack();
    Assert.assertTrue(stack.isEmpty);

    stack.push(1);
    stack.push(2);
    stack.push(3);
    Assert.assertEquals(3, stack.pop());
    Assert.assertEquals(2, stack.pop());
    Assert.assertEquals(1, stack.pop());
    Assert.assertTrue(stack.isEmpty);

## Bounded and unbounded stacks

Stacks come in two varieties: bounded and unbounded. Bounded stack has limited capacity (an int), unbounded has no upper limit.

    Stack stack1 = factory.newStack(10);
    Assert.assertTrue(stack1.isEmpty);

    for (int i = 0; i < 10: i++) {
        stack1.push(i)
    }
    Assert.assertTrue(stack1.isFull());
