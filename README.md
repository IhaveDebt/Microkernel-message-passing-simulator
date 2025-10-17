#!/usr/bin/env python3
"""
Microkernel message passing simulator — processes send messages via the kernel.
Run: python3 src/microkernel_simulator.py
"""
import queue
import threading
import time
from typing import Callable, Dict

class Kernel:
    def __init__(self):
        self.queues: Dict[str, queue.Queue] = {}

    def register(self, name: str):
        q = queue.Queue()
        self.queues[name] = q
        return q

    def send(self, to: str, msg):
        if to in self.queues:
            self.queues[to].put(msg)
        else:
            print(f"[kernel] unknown dest {to}")

class Process(threading.Thread):
    def __init__(self, name: str, kernel: Kernel, handler: Callable):
        super().__init__(daemon=True)
        self.name = name
        self.kernel = kernel
        self.q = kernel.register(name)
        self.handler = handler

    def run(self):
        print(f"[{self.name}] started")
        while True:
            msg = self.q.get()
            if msg == "EXIT": break
            self.handler(self, msg)

def demo():
    k = Kernel()
    def ping_handler(proc, msg):
        print(f"[{proc.name}] received {msg}")
        if msg == "ping": k.send("pong", "pong")
    def pong_handler(proc, msg):
        print(f"[{proc.name}] received {msg}")
    p1 = Process("ping", k, ping_handler); p2 = Process("pong", k, pong_handler)
    p1.start(); p2.start()
    k.send("ping", "ping")
    time.sleep(1)
    k.send("ping", "EXIT"); k.send("pong", "EXIT")

if __name__ == "__main__":
    demo()
