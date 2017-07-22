A stack is a linear list for which all insertions and deletions (and accesses) are made at one end of the list. 

We put item onto top of a stack, or take the top item off. The bottom of the stack is the least accessible item, and it will not be removed until all other items have been deleted. 

Stack features the so called last-in-first-out ("LIFO") behaviour.

    Stack stack = factory.newStack();
    Assert.assertTrue(stack.isEmpty);

    stack.push(1);
    stack.push(2);
    stack.push(3);
    Assert.assertEquals(3, stack.pop());
    Assert.assertEquals(2, stack.pop());
    Assert.assertEquals(1, stack.pop());
    Assert.assertTrue(stack.isEmpty);