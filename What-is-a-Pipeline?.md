In generic computing terms, a "pipeline" is a progressive process where data is passed from one step to another, being evaluated and (usually) modified along the way. Each step in the pipeline takes in the output of the previous step as its input. It optionally modifies the data, then passes it to the next step in the pipeline as output, where it becomes input for that next step, and so on.

In some cases, data is passed "into" the pipeline, meaning the first step is handed a chunk of data to operate on.

In other cases, the first step is handed nothing, and it acquires data to operate and pass to the next step. (In a way, this isn't really an exception -- it was handed data of, well, _nothing_, and it modified that data by replacing it with _something_).

At the end, what comes out of the last step, is the output of the pipeline.

A vehicle assembly line is a pipeline. Each station in the assembly line does one specific thing. It takes input as the partially assembled car chassis, performs its specific task, then passes the chassis to the next station, a little more complete than when it was received. When you combine perhaps hundreds of these stations, a series of parts that goes in one end of the pipeline comes out as an assembled car at the other end.

This is also similar to the game of "Telephone" you might have played when you were young. In that "game" (in quotes, because it wasn't really competative; you couldn't "win"), one person thought up a phrase, and told the next person in a line. That second person told a third, who told a fourth, and so on. The funny part of the game is that what the last person heard usually had _zero_ relationship to what the first person said.

A computing pipeline is clearly more precise than this. Each step in the pipeline is programmed to perform a specific task on the incoming data. It's either knows the exact format of data it will accept, or it can evalute variable data and modify its function based on what it finds. It might evaluate the input data and determine not to make any modifications, thus passing the input out of the step unmodified.

Denina is a pipeline system. It progressively modifies text content through a series of steps ("filters"), then outputs the result at the end. When implemented in a CMS, what comes out the end of the final step is usually output to the page.

* Next: [[Commands and Arguments]]