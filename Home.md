Welcome to the dev-chainer wiki!

1. Run VSCode Insider.
2. Open Chainer related project.
3. Make `.devcontainer` directory and initialize `devcontainer.json` with the following:

```json
{
	"name": "Python Sample",
        "image": "crcrpar/dev-chainer:{NVIDIA-CUDA-IMAGE-TAG}",
        "workspaceFolder": "/workspace",
	"appPort": 9000,
}
```