### What happens if deployments don't get accessed for a long time?

If your deployment doesn't receive any HTTP(S) requests for about 5 hours, it will fall into a light sleep and quickly wake up again if someone or something tries to reach your deployment.

This is the case for both paying and customers on the free plan. The reason for that is the fact that people tend to forget about their old deployments and these just lay around wasting performance.

### How can i prevent now from installing devDependencies?

Just set the environment variable `NODE_ENV` to "production".