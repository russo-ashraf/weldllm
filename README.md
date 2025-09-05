# weld-copilot — NL → Task-Graph Co-Pilot for Robotic Welding (ROS 2)

Converts natural-language work orders into a strict Task-Graph JSON and executes it in Gazebo with MoveIt 2,
Noether/Descartes, and safety guardrails. Designed for shipbuilding/large-part welding.

## Quickstart (Docker)
docker build -t weld-copilot:dev -f docker/Dockerfile .
docker run --rm -it --net=host -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix -v $(pwd):/workspace --gpus all weld-copilot:dev
./scripts/dev_setup.sh
./scripts/run_demo.sh
