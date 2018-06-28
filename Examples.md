# THIS IS WORK IN PROGRESS


`init` code, executed first:

    init()
        a = 1
    end

``loop`` code, executed cyclically:

    loop(ticks, elapsed)
        a = a + 1
        $print("a = ", a)
    end

``ticks`` is a counter, incremented for each call of ``loop``.
``elapsed`` is the amount of elapsed time since the last call, relevant 
only if the area was unloaded in the meantime.
