# Transformer-from-scratch
Currently Creating a Transformer model which will translate German to English
Right now Dataset has been loaded (WMT14).
Tokenization using BPT Trainer (Byte Pair Encoding) has been done.
Embedding has also been made, since no traing has been done currently it has random but unique vectors (512).
Next up will be positional encoding (which is now done)
Moving on to FeedForward Network

Completed the Implementation of FFN which was responsible for increasing the complexity of the model also our model has understood the context of other token in same sequence through attention layers now to process the information also to understand what it contains we are implementing the FFN.

After Implementing the FFN we have 2 more updates that is add & Normalization which is responsible for normalizing the obtained value for each token. Adding the residual connection means we add our original input to the output:  OUTPUT=X+SUBLAYER(X), this ensures that while backpropagation are gradients are not really small and vanishes, also normalizing the outputs to have variance=1 and mean=0, it scales the output at a similar level and stabilizes the learning process. Hence OUTPUT=LAYERNORM(X+SUBLAYER(X)).
