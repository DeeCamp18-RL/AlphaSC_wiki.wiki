``` python
# Sample minibatch from the memory
minibatch = random.sample(self.memory, batch_size)  
# Extract informations from each memory  
for state, action, reward, next_state, done in minibatch:  
    # if done, make our target reward  
    target = reward  
    if not done:  
      # predict the future discounted reward  
      target = reward + self.gamma * \  
               np.amax(self.model.predict(next_state)[0])                 #此处0对应当前循环中的action（猜测可能接受多个action）  
    # make the agent to approximately map  
    # the current state to future discounted reward  
    # We'll call that target_f  
    target_f = self.model.predict(state)  
    target_f[0][action] = target  
    # Train the Neural Net with the state and target_f  
    self.model.fit(state, target_f, epochs=1, verbose=0)  
```