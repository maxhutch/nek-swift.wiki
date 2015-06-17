# Notes



-- Staging-in and -out *directories*: Map directories as Swift
variables and let Swift stage them in and out as needed a la files. stage-in works; stage-out is needed. 

-- Parallelism in iterate: Iterate is mainly a sequential construct.
foreach should be used to parallelize a loop in Swift. That said,
Ketan to send Max an example of a simple pipeline with parallel
stages. I see no reason why the iterate construct should add its own sequential constraints.

-- Provenance: Need to define exact provenance requirements. Enable
Swift provenance and tune it according to the requirements.

-- Globus Transfer data provider: Play with gridFTP to start with.
Mike has something close to Globus data provider working. Try it and
send to Max.

-- local:local test on Tukey: Test over ssh-tunnel and send over.


Action Items

1.

2.

3.