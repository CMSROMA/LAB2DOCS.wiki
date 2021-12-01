3 different ways to register LYSO arrays:

*  Register a single matrix
<pre><code> python3 registerMatrixBatch.py --barcode 606 --batch TestBatch --producer 9 --type 2 --output Array606_v1.xml </code></pre>
* Registers several matrices belonging to the same batch (we provide a .csv file)
<pre><code>python3 registerMatrixBatch.py --file test.csv --batch TestBatch --output test.xml --user <your-cern-username></code></pre>
* Registers a number of matrices from the same producer and of the same type, with
successive barcodes
<pre><code>python3 registerMatrixBatch.py --barcode 6700 --n 10 --batch 'Batch with blanks' --output test-seq.xml --type 1 --
producer 11</code></pre>