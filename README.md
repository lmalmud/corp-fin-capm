# Optional Assignment Submission: CAPM Intuition to Theory to Application
**Assignment:** Write a prompt for an LLM to produce a report that deepens our understanding of a topic presented in class.
* I will use ChatGPT-5 Thinking in combination with VSCode's integrated GitHub Copilot.
* I will deviate slightly from what the assignment is asking, in that I will be using the output of ChatGPT 5 Thinking to help construct a Jupyter notebook, which I will flush out using GitHub Copilot (and also edit by hand)

**Topic:** Helping to build intuition for the CAPM by contrasting theoretical models with realized results, supplemented with formulas and intuition.

**Description:** Something that I have personally struggled with is seeing how textbook projects are mapped to real-life events. This assignment will provide a side-by-side comparison between what the theory predicts *ought* to happen with what *actually* happens. I will also provide intuitive explanations for formulas in hopes of grounding the analysis.

# Exact Prompt

> Hi. Good morning! I would like to build a Jupyter notebook in Python that will help me build intuition for the CAPM formula by contrasting theory with realized returns. Please produce a Jupyter notebook that does this for three stocks. Please include:
> - accessing the data for the three stocks (NVIDIA, HOOD, SPOT) as well as historical data
> - compute the betas for each stock
> - plots for realized returns for theoretical returns
> - explanation and intuition for the CAPM formula
>
> Thank you!

After submitting this prompt, I was given code snippets. I had wanted the downloadable notebook in ``.ipynb`` form, so I did have to submit two more prompts to retrive this. I wonder how I could have modified the original prompt to be more explicit about the desired format.

This prompt was kept fairly simple, because after producing the original notebook, I intended on further enhancing using GitHub Copilot. The produced notebook was not entirely functional (as expected), so I switched to GitHub Copilot, using Calude Sonnet 4 in Agent mode, with the prompt:

> Hi. I am building a Jupyter notebook to help me build intuition for the CAPM by contrasting theoretical results with realized ones. You'll see that the code does not run. In particular, I am obtaining this error:
>
> ```[Error]```
>
> Please resolve this for me, and make any other necessary changes to ensure that the entire notebook runs. Thank you!

After this prompt, the code was functional. I now wanted to turn this project into a finished product:

> Will you please go through the notebook and add more commentary. In particular, please add:
>
> - the formula for the CAPM accompanied by an explanation of all of the variables infolved
> - some intuition for the interpretation of \betas and explanation of how they are computed
> - comments throughout each cell of the code
>
> Please add such commentary in Markdown cells that are dispersed throughout the notebook. Thank you!

I really enjoy prompt writing, so I'll highlight a few of the intentional aspects that went into constructing these prompts:
- Use of "hello" and "good morning" and "thank you:" I've read a [few articles](https://sloanreview.mit.edu/article/three-things-to-know-about-prompting-llms/) that have demonstrated that being kind in prompts can yield better results.
- Use of structure (bullets and ``block comments``): a classic [prompt engineering](https://www.promptingguide.ai/introduction/basics) technique- adding syntactic structure helps to clarify the different components of the desired output
- Requesting data for particular stocks: I was aiming for a [zero-shot](https://www.promptingguide.ai/techniques/zeroshot) prompt, so as to avoid follow up questions, I was very particualr about which stocks I would like data from.
    - Ultimately, this choice might have increased the number of required prompts because I did think about the potential differences in timelines that I would be able to access data from. HOOD went public after the other two requested


# Reflection
It was very hepful for me to be able to associate specefic companies and numbers with the theory we've been studying. Furthermore, I find the way that the outputs of LLMs explain concepts really helps me to understand what is going on. In particular, the explanation of $\beta$ was very clear to me- the division for different numerical values of $\beta$ and their corresponding financial interpretations.

Furthermore, the explanations for why these *particular stocks* outperformed the CAPM was very helpful in building intuition. Reminds me of what George Box said:

> Essentially, all models are wrong, but some are useful.

# LLM Output
You will find the original output from ChatGPT 5 Thinking in ```CAPM_Intuition_Notebook.ipynb```. You'll see that this code is not entirely functional.

With the help of GitHub Copilot, I revised the output and produced ```CAPM_Intuition_Notebook_Revised.ipynb```.