**Extract electrical current signal for each base in Guppy basecalled fast5**

For those involved in ONT sequencing they are probably have a very basic question: how can we get the current intensity signal for each basecalled base? Because this is a fundamental problem that will confuse the intuitive understanding of ONT sequencing data and the more personalized development.
In the latest version of Guppy, the ONT official has already provided similar records in the fast5 file, but it will take a diligent person to extract them in a more readable way. What I have provided here is just such a tool.
In this session, I will also outline the specific principles and details of the software implementation.