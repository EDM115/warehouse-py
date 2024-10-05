# `warehouse-py`
A set of Python warehouse/stock-management practicals. The folder evolves across `TP1`, `TP2`, and `TP3`, adding more container and service structure as it goes. The later project includes a FastAPI app with routes, Docker support, Compose files, CI config, and its own README.  
This is not one monolithic Python package, it is a progression of TPs. `TP1` is simpler, `TP2` brings in Compose/startup helpers, and `TP3` is the most complete service-style version.  
For the FastAPI version :
```bash
cd TP3/stock_management
uvicorn app.main:app --host 0.0.0.0 --port 8000
```
Or build it as a container from the same folder if you want to follow the Docker path. When a TP has its own README, read that first.
