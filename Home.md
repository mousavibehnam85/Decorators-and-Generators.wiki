Welcome to the Decorators-and-Generators wiki!

# creating decorators, understanding generator functions, employing generator expressions, and applying both in-built and custom decorators to functions.

     # Creating Decorators:  Implement custom decorators that modify the behavior of other functions.
     #Use decorators for logging, timing functions, etc.

     # Understanding Generators:  Develop generator functions using yield to produce sequences lazily

     # Generator Expressions: Utilize generator expressions for concise creation of generators

     # Using Decorators: Apply both in-built decorators (e.g., @property, @staticmethod) and custom decorators to functions for specific 
     functionalities.

     import time

     # Custom decorator to measure execution time
     def measure_time(func):
         def wrapper(*args, **kwargs): #encapsulate the modifications or additional behavior that needs to be applied to the original function
             start_time = time.time() #retrieves the current time when executed and assigns it to the variable start_time
             result = func(*args, **kwargs)
     #is used to call another function (func) by unpacking the arguments (*args) and keyword arguments (**kwargs) dynamically.
        
             end_time = time.time()
             print(f"Execution time of '{func.__name__}': {end_time - start_time} seconds")
             return result
         return wrapper

     # Custom generator function using yield
     def custom_generator(limit):
         num = 0
         while num < limit:
             yield num
             num += 1

     # Example of a generator expression
     generator_expr = (x for x in range(5))

     # Applying the custom decorator to a function
     @measure_time #we will go to measure time, then execute the arguments of this wrapper, then the rest of function wrapper inside 
     measure_time function
     def some_function():
         # Simulating some computation
         time.sleep(2) #will cause the program to sleep or wait for 2 seconds before resuming further execution
         print("Function executed.")

     # Example usage:
     if __name__ == "__main__":
         # Using the custom generator
         gen = custom_generator(5)
         print("Custom generator:", list(gen))
     # I believe since we doen't return any value to custom_generator we need to list whatever happens in it.
    
         # Using the generator expression
         print("Generator expression:", list(generator_expr))

         # Executing the decorated function
         some_function()

<img width="1030" alt="Screen Shot 2024-01-13 at 10 09 45 PM" src="https://github.com/mousavibehnam85/Decorators-and-Generators/assets/154640858/a192b05f-3d17-483a-a207-e303a5aa7fa6">
