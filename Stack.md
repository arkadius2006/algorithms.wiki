## Structure and operations
A stack is a linear list for which all insertions and deletions (and accesses) are made at one end of the list. 

We _push_ item onto top of a stack, or _pop_ item off. Also we can access _top_ item without removing it from stack.

Stack features the so called last-in-first-out ("LIFO") behaviour. This is demonstrated by the following snapshot.

    @Test
    public void testStack() {
        Stack stack = factory.newStack();
        Assert.assertTrue(stack.isEmpty);

        stack.push(1);
        stack.push(2);
        stack.push(3);
        Assert.assertEquals(3, stack.pop());
        Assert.assertEquals(2, stack.pop());
        Assert.assertEquals(1, stack.pop());
        Assert.assertTrue(stack.isEmpty);
    }

## Bounded and unbounded stacks

Stacks come in two varieties: bounded and unbounded. Bounded stack has limited capacity (an int), unbounded has no upper limit.

    @Test
    public void testBoundedStack() {
        Stack stack1 = factory.newStack(10);
        Assert.assertTrue(stack1.isEmpty);

        for (int i = 0; i < 10: i++) {
            stack1.push(i)
        }
        Assert.assertTrue(stack1.isFull());
    }

## Stack underflow and overflow
Attempting to pop from empty stack results in stack underflow. Attempting to push to full stack (bounded variety) results in stack overflow.

    @Test(expected = UnderflowException.class)
    public void testStackUnderflow1() {
        Stack stack1 = factory.newStack();
        Assert.assertTrue(stack1.isEmpty());

        stack1.pop();
    }

    @Test(expected = UnderflowException.class)
    public void testStackUnderflow2() {
        Stack stack2 = factory.newStack(10);
        Assert.assertTrue(stack2.isEmpty());

        stack2.pop();
    }

    @Test(expected = OverflowException.class)
    public void testStackOverlow() {
        Stack stack3 = factory.newStack(10);
        Assert.assertTrue(stack3.isEmpty());
    
        for (int i = 0; i < 10; i++) {
            stack3.push(i);
        }
        Assert.assertTrue(stack3.isFull());

        stack3.push(10)
    }