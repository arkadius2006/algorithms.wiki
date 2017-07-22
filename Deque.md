## Structure and operations
Deque is a linear list for which all insertions and deletions (and acceses) are made at the ends of the list.

When referring to deques we speak of the left and the right ends.

    @Test
    public void testDeque() {
        Deque deque = factory.newDeque();
        Assert.assertTrue(deque.isEmpty());

        deque.enqueuLeft(1);
        deque.enqueRight(2);
        deque.enqueLeft(3);
        deque.enqueuRight(4);

        Assert.assertEquals(3, deque.dequeLeft());
        Assert.assertEquals(1, deque.dequeueLeft());
        Assert.assertEquals(4, deque.dequeueRight());
        Assert.assertEquals(2, deque.dequeuRight())
        Assert.assertTrue(deque.isEmpty());
    }
