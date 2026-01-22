
# Optimization Explanations - CC Lab 2

## 1. Checkout Optimization
- **Bottleneck**: The initial implementation used a very inefficient O(N*M) loop to calculate the total fee. It iterated through every event and then incremented a counter one by one for the value of the fee (e.g., `while fee > 0: total += 1`). This is extremely slow for large numbers.
- **Change Made**: I replaced the nested loops with a single SQL query: `SELECT SUM(fee) FROM events`.
- **Reason for Improvement**: Database engines are highly optimized for aggregation operations like `SUM`. By offloading the calculation to the database (which runs in C/C++), we avoid the overhead of Python loops and unnecessary CPU cycles, reducing complexity from O(total_fee_value) to effectively O(1) for the application logic.

## 2. Events Optimization
- **Bottleneck**: There was an intentional "busy wait" loop (`for i in range(3000000): ...`) added to the `/events` endpoint. This loop performed useless modulo arithmetic 3 million times, consuming CPU and blocking the thread from responding.
- **Change Made**: I commented out the entire waste loop.
- **Reason for Improvement**: Removing blocking code allows the server to process the request immediately and return the response without performing unnecessary CPU-intensive work.

## 3. My-Events Optimization
- **Bottleneck**: Similar to the events endpoint, the `/my-events` endpoint contained a "dummy" loop (`for _ in range(1500000): dummy += 1`) that iterated 1.5 million times, artificially delaying the response.
- **Change Made**: I commented out the dummy loop.
- **Reason for Improvement**: Eliminating the artificial delay frees up the CPU to handle the actual request logic (fetching data from the DB and rendering the template) instantly.
