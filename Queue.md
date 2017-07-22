## Structure and operations
A queue is a linear list for which all insertions are made at one end of the list; all deletions (and accesses)
are made from the other end.

With queues we speak of the _front_ and the _rear_ of the queue, also known as head and tail. Items are _enqueued_  to the rear of the queue, and are _dequeued_ from the front position.

Queues feature the so called first-in-first-out "FIFO" behaviour. This is demonstrated by the following snapshot.

    @Test
    public void testQueue() {
        Queue queue = factory.newQueue();
        Assert.assertTrue(queue.isEmpty);

        queue.enqueue(1);
        queue.enqueue(2);
        queue.enqueue(3);
        Assert.assertEquals(1, queue.dequeue());
        Assert.assertEquals(2, queue.dequeue());
        Assert.assertEquals(3, queue.dequeue())
        Assert.assertTrue(queue.isEmpty)
    }
   