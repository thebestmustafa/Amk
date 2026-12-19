"""Duman içinde camdan ışıyan pembe lilyumlar (pygame + numpy, harflerle çizim).

Kontroller: Boşluk = duraklat, R = başa sar, S = kayıt (lossless), Shift+S = kayıt (sosyal),
Esc = kaydı iptal et / çık.
Komut satırı: python lilyumlar.py --export social   (pencere açmadan videoya yazar)
Gerekenler : pip install pygame numpy "imageio[ffmpeg]"
"""
from __future__ import annotations

import argparse
import math
import os
import time
from pathlib import Path

import numpy as np
import pygame

# ============================================================== genel ayarlar
TAU = math.tau
WIDTH, HEIGHT = 1080, 1920
VIEW_WIDTH = 1.0
HALF = HEIGHT / WIDTH / 2
SEED = 11
FPS = 30
INTRO_SECONDS, LOOP_SECONDS = 9.0, 12.0
VIDEO_SCALE = 1.0
VIDEO_FOLDER = "videolar"
USERNAME = "@lilyum"
DETAIL_CELL = 1.3e-4

# yazı / ızgara
FONT_NAMES = "consolas,couriernew,dejavusansmono,menlo,monospace"
BOLD = True
CHAR_SIZE, MIN_CHAR_SIZE, LINE_HEIGHT = 15, 7, 1.15
HUD_SIZE, HUD_MARGIN = 22, 36
HUD_COLOR, HUD_DIM = (255, 225, 240), (190, 150, 175)
BACKGROUND = (8, 3, 12)
CELL_FILL = 0.10
BRIGHTNESS, CHAR_GAIN = 1.10, 1.45
TONE_K, SMOOTHING = 2.4, 0.35

# malzeme (tür) numaraları
SMOKE_M, PETAL_M, GREEN_M, FILAMENT_M, ANTHER_M, PISTIL_M, STIGMA_M, SPARK_M = range(8)
RAMPS = (" .,:;~-=+",          # duman
         " .:-=+*#%@",         # taç yaprak
         " .,;/|\\tfL",        # yeşillik
         " .:+*xX#@",          # filament
         " o0O8&@#",           # anther
         " :+*#%@",            # pistil
         " *+xX#@",            # stigma
         " .+*#@")             # kıvılcım
KIND_GLOW = (0.60, 0.80, 0.30, 0.90, 0.70, 0.70, 0.80, 1.40)
GLOW_RADII, GLOW_GAINS = (2, 8, 20), (0.16, 0.20, 0.16)
NEON_GLOW, NEON_SHARE = "#ff4fb8", 0.45
LUMA = np.array([0.2126, 0.7152, 0.0722], np.float32)
LIGHT_DIR = np.array([-0.4, 0.6, 0.7], np.float32) / np.linalg.norm([-0.4, 0.6, 0.7])

# lilyum
PETAL_STEPS = (96, 32)
PETAL_WIDTH, SEPAL_WIDTH, PETAL_CUP, PETAL_RUFFLE = 0.29, 0.24, 0.22, 0.02
CLOSED_PROFILE = [8, 9, 5, -2, -10, -20]
OPEN_PROFILE = [[10, 28, 52, 78, 100, 118],
                [12, 22, 40, 62, 82, 98]]
PETAL_BASE, PETAL_TIP, PETAL_RIM = "#ffc2de", "#ff4f9d", "#ffe6f2"
PETAL_STRIPE, PETAL_THROAT = "#b5104f", "#d9f58a"
BREATH, GLOW_BREATH, NOD, ROLL, SWAY = 0.10, 0.15, 2.5, 2.0, 3.0
CAUSTIC, CAUSTIC_SHARPNESS, FILL_HEAD = 0.8, 8.0, 1.2

FILAMENT_REACH, FILAMENT_SPREAD, PISTIL_REACH = 0.60, 0.35, 0.70
ANTHER_LENGTH, ANTHER_RADIUS = 0.16, 0.022
PISTIL_COLOR, FILAMENT_COLOR, STIGMA_COLOR = "#ffd7e6", "#f5e6c8", "#ff7aaa"
FILAMENT_LIGHT, ANTHER_LIFT, ANTHER_BLEND = 3.0, 1.6, 0.85
ANTHER_COLORS = [("#7a2a10", "#e8782a"), ("#6a1e1e", "#d9503a")]

# çiçek yerleşimi: x, y, z, eksen, boyut, dönüş(°), (başlangıç, bitiş sn), anther, sapın yönü
LILIES = [
    (0.50, 0.78, 0.00, (0.00, 0.30, 1.0), 0.33, 20, (1.2, 4.8), 0, (0.10, 0.45, 1.0)),
    (0.24, 0.60, -0.05, (-0.55, 0.25, 1.0), 0.25, 70, (2.0, 5.6), 1, (-0.2, 0.40, 1.0)),
    (0.77, 0.58, -0.05, (0.55, 0.30, 1.0), 0.24, 140, (2.6, 6.2), 0, (0.2, 0.40, 1.0)),
    (0.30, 0.98, -0.10, (-0.50, -0.15, 1.0), 0.21, 200, (3.4, 7.0), 1, (-0.1, 0.30, 1.0)),
    (0.72, 1.05, -0.10, (0.55, -0.10, 1.0), 0.20, 260, (4.2, 7.8), 0, (0.1, 0.30, 1.0)),
]
BUD_BASE, BUD_AXIS = (0.47, 0.50, -0.02), (-0.12, 1.0, 0.12)
BUD_RADIUS, BUD_LENGTH, BUD_TWIST, BUD_LIGHT, SEAM_LIGHT = 0.042, 0.20, 45, 1.0, 1.0
BUD_DEEP, BUD_PINK = "#8a1f5c", "#ff6fae"
BUD_TIMES = (0.8, 3.6)

# yeşillik
STEM_COLOR, STEM_LIGHT, STEM_DEPTH, STEM_TIMES = "#2f8f5b", 0.16, -0.12, (0.3, 3.5)
STEMS = [
    ([(0.50, 0.80), (0.51, 1.10), (0.50, 1.50), (0.50, 1.85)], 0.007),
    ([(0.24, 0.62), (0.22, 0.90), (0.40, 1.40), (0.49, 1.85)], 0.006),
    ([(0.77, 0.60), (0.80, 0.95), (0.62, 1.40), (0.51, 1.85)], 0.006),
    ([(0.30, 1.00), (0.27, 1.20), (0.42, 1.50), (0.49, 1.85)], 0.006),
    ([(0.72, 1.07), (0.74, 1.25), (0.60, 1.55), (0.51, 1.85)], 0.006),
    ([(0.47, 0.52), (0.48, 0.90), (0.50, 1.40), (0.50, 1.85)], 0.005),
]
LEAF_COLOR, LEAF_RIM, LEAF_LIGHT, LEAF_FOLD, LEAF_TIMES = "#1f7a4a", "#8fe3a0", 0.55, 0.25, (1.5, 4.5)
LEAVES = [
    ([(0.50, 1.45), (0.36, 1.26), (0.22, 1.20), (0.10, 1.30)], 0.040, 40, -0.05),
    ([(0.50, 1.50), (0.64, 1.30), (0.78, 1.26), (0.90, 1.38)], 0.040, -40, -0.05),
    ([(0.50, 1.62), (0.40, 1.50), (0.30, 1.50), (0.22, 1.58)], 0.030, 30, -0.08),
]
FIBERS, FIBER_ROOT = 26, (0.50, 1.62)
FIBER_TARGETS = [(l[0], l[1]) for l in LILIES] + [(BUD_BASE[0], BUD_BASE[1])]
FIBER_TIMES = ((0.8, 4.0), (2.0, 3.5))
FIBER_WIDTH, FIBER_LIGHT = 0.0035, 2.2
FIBER_COLORS, FIBER_CHANCE = ["#ffd7a8", "#ff9ec8", "#fff2d6"], [0.4, 0.4, 0.2]

# duman
SMOKE_COPPER, SMOKE_ROSE, SMOKE_CREST = "#c0643c", "#e0508f", "#ffb4cf"
SMOKE_COVER, SMOKE_AURA, SMOKE_TOP, SMOKE_REACH = (0.35, 0.65), 1.0, 0.55, 0.18
SMOKE_LIGHT, SMOKE_LINES, SMOKE_SHARPNESS = 70.0, (3.0, 5.0), 10.0
SMOKE_VEIL, SMOKE_EDGE, SMOKE_WISP, SMOKE_HAZE = 0.55, 0.80, 0.60, 0.15
SMOKE_TIMES = (0.5, 3.0, 3.0)

# kıvılcım
SPARKLES, GLITTER, GLITTER_SPREAD = 48, 90, 0.22
SPARKLE_TIMES, SPARK_ARM, SPARK_COLOR = (6.0, 8.5), 0.55, "#fff0f8"


# ============================================================ yardımcı işlevler
def rgb(c) -> np.ndarray:
    if isinstance(c, str):
        c = c.lstrip("#")
        return np.array([int(c[i:i + 2], 16) for i in (0, 2, 4)], np.float32)
    return np.asarray(c, np.float32)


def normalize(v) -> np.ndarray:
    v = np.asarray(v, np.float32)
    return v / np.maximum(np.linalg.norm(v, axis=-1, keepdims=True), 1e-8)


def smoothstep(e0, e1, x):
    t = np.clip((np.asarray(x, np.float64) - e0) / (e1 - e0), 0.0, 1.0)
    return (t * t * (3 - 2 * t)).astype(np.float32)


def mix(a, b, t):
    t = np.asarray(t, np.float32)
    if t.ndim:
        t = t[..., None]
    return a + (b - a) * t


def spike(x, sharpness):
    return np.power(np.clip(x, 0.0, 1.0), sharpness)


def world(x, y, z=0.0) -> np.ndarray:
    """Tasarım koordinatı (x: 0..1, y: yukarıdan aşağı) -> dünya koordinatı."""
    return np.array([(x - 0.5) * VIEW_WIDTH, (HALF - y) * VIEW_WIDTH, z], np.float32)


def rotation(axis, angle) -> np.ndarray:
    x, y, z = normalize(axis)
    c, s = math.cos(angle), math.sin(angle)
    t = 1 - c
    return np.array([[t * x * x + c, t * x * y - s * z, t * x * z + s * y],
                     [t * x * y + s * z, t * y * y + c, t * y * z - s * x],
                     [t * x * z - s * y, t * y * z + s * x, t * z * z + c]], np.float32)


def flower_frame(axis, spin) -> np.ndarray:
    """Satırları yerel x, y(eksen), z olan ortonormal matris (nokta @ frame = dünya)."""
    y = normalize(axis)
    ref = np.array([0, 1, 0], np.float32) if abs(y[1]) < 0.95 else np.array([1, 0, 0], np.float32)
    x = normalize(np.cross(y, ref))
    z = np.cross(x, y)
    c, s = math.cos(spin), math.sin(spin)
    return np.stack([c * x + s * z, y, -s * x + c * z]).astype(np.float32)


def sheet_area(grid: np.ndarray) -> np.ndarray:
    du, dv = np.gradient(grid, axis=0), np.gradient(grid, axis=1)
    return np.linalg.norm(np.cross(du, dv), axis=-1)


def bezier(points, n: int) -> np.ndarray:
    p = np.asarray(points, np.float32)
    t = np.linspace(0, 1, n, dtype=np.float32)[:, None]
    deg = len(p) - 1
    out = np.zeros((n, 3), np.float32)
    for i in range(deg + 1):
        out += math.comb(deg, i) * t ** i * (1 - t) ** (deg - i) * p[i]
    return out


def tube(path, radius, around: int):
    path = np.asarray(path, np.float32)
    n = len(path)
    radius = np.broadcast_to(np.asarray(radius, np.float32), (n,)).copy()
    grad = np.gradient(path, axis=0)
    t = normalize(grad)
    ref = np.tile(np.array([0, 0, 1], np.float32), (n, 1))
    ref[np.abs(t[:, 2]) > 0.95] = (1, 0, 0)
    a = normalize(np.cross(t, ref))
    b = np.cross(t, a)
    ang = np.linspace(0, TAU, around, endpoint=False, dtype=np.float32)
    nrm = np.cos(ang)[None, :, None] * a[:, None] + np.sin(ang)[None, :, None] * b[:, None]
    pos = path[:, None] + radius[:, None, None] * nrm
    seg = np.linalg.norm(grad, axis=1)
    area = np.broadcast_to((seg * TAU * radius / around)[:, None], (n, around))
    return (pos.reshape(-1, 3).astype(np.float32), nrm.reshape(-1, 3).astype(np.float32),
            area.reshape(-1).astype(np.float32))


def _hash(ix, iy, seed):
    h = (ix.astype(np.int64) * 374761393 + iy.astype(np.int64) * 668265263 + seed * 2147483647) & 0xFFFFFFFF
    h = ((h ^ (h >> 13)) * 1274126177) & 0xFFFFFFFF
    h = h ^ (h >> 16)
    return (h & 0xFFFF) / 65535.0


def _noise(x, y, seed):
    ix, iy = np.floor(x), np.floor(y)
    fx, fy = x - ix, y - iy
    u, v = fx * fx * (3 - 2 * fx), fy * fy * (3 - 2 * fy)
    a, b = _hash(ix, iy, seed), _hash(ix + 1, iy, seed)
    c, d = _hash(ix, iy + 1, seed), _hash(ix + 1, iy + 1, seed)
    return (a + (b - a) * u) + ((c + (d - c) * u) - (a + (b - a) * u)) * v


def fbm(x, y, octaves: int, seed: int):
    x, y = np.asarray(x, np.float64), np.asarray(y, np.float64)
    total, norm, amp = 0.0, 0.0, 0.5
    for k in range(octaves):
        total = total + amp * _noise(x + 17.3 * k, y + 9.1 * k, seed + k)
        norm += amp
        x, y, amp = x * 2.0, y * 2.0, amp * 0.5
    return (total / norm).astype(np.float32)


def box_blur(a, radius: int, axis: int, mode: str = "edge") -> np.ndarray:
    a = np.asarray(a, np.float32)
    if radius < 1:
        return a
    pad = [(0, 0)] * a.ndim
    pad[axis] = (radius + 1, radius)
    c = np.cumsum(np.pad(a, pad, mode=mode), axis=axis, dtype=np.float64)
    n = a.shape[axis]
    hi = np.take(c, np.arange(2 * radius + 1, 2 * radius + 1 + n), axis=axis)
    lo = np.take(c, np.arange(0, n), axis=axis)
    return ((hi - lo) / (2 * radius + 1)).astype(np.float32)


def soft_glow(a, radius: int) -> np.ndarray:
    r = max(1, round(radius * 0.6))
    a = np.asarray(a, np.float32)
    for _ in range(3):
        a = box_blur(box_blur(a, r, 0, "constant"), r, 1, "constant")
    return a


def tone(light: np.ndarray) -> np.ndarray:
    x = np.maximum(light, 0) / 255.0
    out = 255.0 * (1.0 - np.exp(-TONE_K * x)) / (1.0 - math.exp(-TONE_K))
    return np.clip(out, 0, 255).astype(np.float32)


def petal_color(s, v):
    c = mix(rgb(PETAL_BASE), rgb(PETAL_TIP), smoothstep(0.1, 0.85, s))
    c = mix(c, rgb(PETAL_RIM), 0.65 * smoothstep(0.7, 1.0, np.abs(v)))
    c = mix(c, rgb(PETAL_STRIPE), 0.35 * np.exp(-(v / 0.12) ** 2) * smoothstep(0.15, 0.5, s))
    return mix(c, rgb(PETAL_THROAT), 0.9 * smoothstep(0.28, 0.0, s))


# ================================================================== sahne
class Lily:
    STEPS = 240

    def __init__(self, spec, rng, detail: float):
        x, y, z, axis, size, spin, times, anther, stamen_axis = spec
        self.steps = tuple(max(16, round(n * detail)) for n in PETAL_STEPS)
        self.center, self.size, self.times = world(x, y, z), size, times
        self.frame = flower_frame(axis, math.radians(spin))
        self.anther_colors = tuple(rgb(c) for c in ANTHER_COLORS[anther])
        self.offset = rng.uniform(0, TAU)
        self.nod_axis = (math.cos(self.offset), 0.0, math.sin(self.offset))
        parts = [self._petal(k, rng) for k in range(6)]
        (self.kind, self.step, phi, self.across, self.lift, self.s, self.v,
         self.color, self.shimmer) = (np.concatenate(p) for p in zip(*parts))
        self.cos_phi, self.sin_phi = np.cos(phi), np.sin(phi)
        grid = self.local(1.0).reshape(6, *self.steps, 3)
        self.area = np.concatenate([sheet_area(g).ravel() for g in grid]).astype(np.float32)
        self._stamens(rng, normalize(self.frame @ np.asarray(stamen_axis, np.float32)))

    def _petal(self, k: int, rng):
        kind = k % 2
        width = SEPAL_WIDTH if kind else PETAL_WIDTH
        s, v = (g.ravel().astype(np.float32) for g in
                np.meshgrid(np.linspace(0, 1, self.steps[0]), np.linspace(-1, 1, self.steps[1]), indexing="ij"))
        wave = 17 * s + rng.uniform(0, TAU) + 1.2 * np.sign(v)
        shape = np.maximum(np.sin(math.pi * (0.07 + 0.93 * s) ** 0.95), 0.0) ** 0.80
        lift = (PETAL_CUP * v ** 2 - 0.055 * np.exp(-(v / 0.16) ** 2)) * shape * width / 0.29
        lift = lift + PETAL_RUFFLE * np.sin(wave) * np.abs(v) ** 2.5 * shape
        shimmer = fbm(s * 5.0 + 3.1 * k, v * 2.2 + 7.0 * k, 3, 50 + k)
        n = len(s)
        phi = TAU * k / 6 + rng.uniform(-0.06, 0.06)
        return (np.full(n, kind), np.rint(s * self.STEPS).astype(np.int64), np.full(n, phi, np.float32),
                (v * shape * width).astype(np.float32), lift.astype(np.float32), s, v,
                petal_color(s, v).astype(np.float32), shimmer.astype(np.float32))

    def _stamens(self, rng, up):
        # up yerel eksene (0,1,0) paralelse çapraz çarpım sıfırlanır; yedek eksen kullan
        ref = (0.0, 0.0, 1.0) if abs(float(up[2])) < 0.99 else (1.0, 0.0, 0.0)
        side = normalize(np.cross(up, ref)).astype(np.float32)
        ahead = np.cross(up, side)
        lines, anthers = [], []
        for k in range(7):
            pistil = k == 6
            angle = TAU * (k + 0.5) / 6 + rng.uniform(-0.15, 0.15)
            out = math.cos(angle) * side + math.sin(angle) * ahead
            reach = PISTIL_REACH if pistil else FILAMENT_REACH * rng.uniform(0.92, 1.05)
            spread = 0.10 if pistil else FILAMENT_SPREAD * rng.uniform(0.85, 1.1)
            path = bezier([up * 0.05, up * reach * 0.4 + out * 0.17 * spread,
                           up * reach * 0.8 + out * 0.38 * spread, up * reach + out * spread], 48)
            radius = np.linspace(0.016, 0.022, 48) if pistil else np.linspace(0.012, 0.008, 48)
            pos, _, area = tube(path, radius, 10)
            lines.append((pos, area, np.tile(rgb(PISTIL_COLOR if pistil else FILAMENT_COLOR), (len(pos), 1))))
            anthers.append((path[4:], np.zeros_like(path[4:]),
                            np.full(len(path) - 4, PISTIL_M if pistil else FILAMENT_M)))
            if pistil:
                ball = normalize(rng.normal(0, 1, (700, 3)).astype(np.float32))
                lobes = 1.0 + 0.22 * np.cos(3 * np.arctan2(ball[:, 2], ball[:, 0]))
                anthers.append((path[-1] + ball * np.array([0.040, 0.026, 0.040]) * lobes[:, None], ball,
                                np.full(len(ball), STIGMA_M)))
            else:
                along = np.linspace(-1, 1, 18, dtype=np.float32)[:, None]
                tangent = normalize(path[-1] - path[-6])
                bar = path[-1] + 0.5 * ANTHER_LENGTH * along * tangent + 0.015 * along ** 2 * out
                pos, nrm, _ = tube(bar, ANTHER_RADIUS * np.sqrt(np.clip(1.15 - along[:, 0] ** 2, 0, 1)), 12)
                anthers.append((pos, nrm, np.full(len(pos), ANTHER_M)))
        self.line_pos, line_area, line_color = (np.concatenate(p).astype(np.float32) for p in zip(*lines))
        self.line_color = line_color * (FILAMENT_LIGHT * line_area * self.size ** 2)[:, None]
        self.anther_pos, self.anther_nrm, self.anther_kind = (np.concatenate(p) for p in zip(*anthers))
        self.anther_pos = self.anther_pos.astype(np.float32)
        self.anther_nrm = self.anther_nrm.astype(np.float32)

    def curves(self, bloom: float):
        s = np.linspace(0, 1, self.STEPS + 1)
        knots = np.linspace(0, 1, 6)
        closed = np.interp(s, knots, CLOSED_PROFILE)
        opened = np.stack([np.interp(s, knots, p) for p in OPEN_PROFILE])
        theta = np.radians(closed + (opened - closed) * bloom)
        step = 1.0 / self.STEPS
        r = 0.05 + np.cumsum(np.sin(theta), axis=1) * step
        h = np.cumsum(np.cos(theta), axis=1) * step
        return tuple(a.ravel().astype(np.float32) for a in (np.sin(theta), np.cos(theta), r, h))

    def local(self, bloom: float) -> np.ndarray:
        sin, cos, r, h = self.curves(bloom)
        key = self.kind * (self.STEPS + 1) + self.step
        radial = r[key] - self.lift * cos[key]
        height = h[key] + self.lift * sin[key]
        across = self.across * (0.55 + 0.45 * bloom)
        return np.stack([radial * self.cos_phi - across * self.sin_phi, height,
                         radial * self.sin_phi + across * self.cos_phi], 1) * self.size

    def state(self, seconds: float, phase: float):
        t0, t1 = self.times
        span = t1 - t0
        fill = (seconds - t0) / span * 1.25
        bloom = float(smoothstep(t0 + 0.25 * span, t1, seconds)) * (1 - 0.5 * BREATH * (1 - math.cos(phase + self.offset)))
        glow = 1 + GLOW_BREATH * math.sin(phase + self.offset)
        return fill, bloom, glow

    def placement(self, phase: float, turn: np.ndarray, pivot: np.ndarray):
        nod = rotation(self.nod_axis, math.radians(NOD) * math.sin(phase + 2 * self.offset))
        matrix = self.frame @ nod.T @ turn.T
        return matrix, (self.center - pivot) @ turn.T + pivot


class Bud:
    def __init__(self, rng, detail: float):
        self.base = world(*BUD_BASE)
        frame = flower_frame(BUD_AXIS, 0.0)
        self.offset = rng.uniform(0, TAU)
        self.nod_axis = (math.cos(self.offset), 0.0, math.sin(self.offset))
        s, a = np.meshgrid(np.linspace(0, 1, round(130 * detail), dtype=np.float32),
                           np.linspace(0, TAU, round(110 * detail), endpoint=False, dtype=np.float32),
                           indexing="ij")
        twist = a + math.radians(BUD_TWIST) * s
        lobes = 1 + 0.08 * np.cos(3 * twist)
        r = BUD_RADIUS * np.maximum(np.maximum(np.sin(math.pi * s ** 1.6), 0) ** 0.7 * lobes, 0.14 * (1 - s))
        grid = np.stack([r * np.cos(a), s * BUD_LENGTH, r * np.sin(a)], -1) @ frame
        self.pos = grid.reshape(-1, 3).astype(np.float32)
        self.s = s.ravel()
        seam = np.exp(-(1 + np.cos(3 * twist)) / 0.05)
        color = mix(rgb(BUD_DEEP), rgb(BUD_PINK), smoothstep(0.25, 0.85, s))
        color = mix(color, rgb(PETAL_RIM), np.maximum(seam, smoothstep(0.88, 1.0, s)))
        color = mix(color, rgb(STEM_COLOR), smoothstep(0.14, 0.03, s))
        light = BUD_LIGHT * (1 + SEAM_LIGHT * seam + 0.8 * smoothstep(0.86, 1.0, s))
        self.color = (color * light[..., None]).reshape(-1, 3).astype(np.float32)
        self.area = sheet_area(grid).ravel().astype(np.float32)

    def placement(self, phase: float, turn: np.ndarray, pivot: np.ndarray):
        nod = rotation(self.nod_axis, math.radians(NOD) * math.sin(phase + self.offset))
        return nod.T @ turn.T, (self.base - pivot) @ turn.T + pivot


class Greenery:
    def __init__(self, rng, detail: float):
        self.detail = detail
        parts = [self._stem(path, radius) for path, radius in STEMS]
        parts += [self._leaf(*leaf) for leaf in LEAVES]
        parts += [self._fiber(i, rng) for i in range(FIBERS)]
        self.pos, self.color, self.area, self.u, self.start, self.length = (
            np.concatenate(p).astype(np.float32) for p in zip(*parts))

    @staticmethod
    def _timed(n, start, length):
        return np.full(n, start, np.float32), np.full(n, length, np.float32)

    def _stem(self, points, radius):
        around = max(10, round(22 * self.detail))
        path = bezier([world(x, y, STEM_DEPTH) for x, y in points], round(220 * self.detail))
        pos, _, area = tube(path, radius, around)
        u = np.repeat(np.linspace(1, 0, len(path)), around)
        color = np.tile(rgb(STEM_COLOR) * STEM_LIGHT, (len(pos), 1))
        return (pos, color, area, u, *self._timed(len(pos), STEM_TIMES[0], STEM_TIMES[1] - STEM_TIMES[0]))

    def _leaf(self, points, width, twist, depth):
        n, m = round(140 * self.detail), max(8, round(16 * self.detail))
        path = bezier([world(x, y, depth) for x, y in points], n)
        s = np.linspace(0, 1, n, dtype=np.float32)
        v = np.linspace(-1, 1, m, dtype=np.float32)
        tangent = normalize(np.gradient(path, axis=0))
        side0 = normalize(np.cross(tangent, (0.0, 0.0, 1.0)))
        normal0 = np.cross(tangent, side0)
        turn = np.radians(twist) * s[:, None]
        side = np.cos(turn) * side0 + np.sin(turn) * normal0
        normal = np.cos(turn) * normal0 - np.sin(turn) * side0
        half = width * np.maximum(np.sin(mathmath.pi * s ** 0.8), 0) ** 0.7
        across = v[None, :, None] * half[:, None, None]
        grid = path[:, None] + across * side[:, None] + LEAF_FOLD * np.abs(across) * normal[:, None]
        rim = smoothstep(0.70, 1.0, np.abs(v))[None].repeat(n, 0)
        mid = np.exp(-(v / 0.12) ** 2)[None].repeat(n, 0)
        color = mix(rgb(LEAF_COLOR), rgb(LEAF_RIM), rim) * (LEAF_LIGHT * (1 + 1.6 * rim + 0.6 * mid))[..., None]
        u = np.repeat(s, m)
        return (grid.reshape(-1, 3), color.reshape(-1, 3), sheet_area(grid).ravel(), u,
                *self._timed(n * m, LEAF_TIMES[0], LEAF_TIMES[1] - LEAF_TIMES[0]))

    def _fiber(self, i: int, rng):
        n = round(260 * self.detail)
        target = np.array(FIBER_TARGETS[i % len(FIBER_TARGETS)]) + rng.normal(0, 0.035, 2)
        root = np.array(FIBER_ROOT) + (rng.normal(0, 0.018), 0.0)
        lift = (rng.normal(0, 0.05), -rng.uniform(0.25, 0.5))
        bend = (rng.normal(0, 0.10), rng.uniform(0.08, 0.3))
        depth = rng.uniform(-0.06, 0.06)
        path = bezier([world(*root, depth), world(*(root + lift), depth), world(*(target + bend), depth),
                       world(*target, depth)], n)
        u = np.linspace(0, 1, n, dtype=np.float32)
        tangent = normalize(np.gradient(path, axis=0))
        across = np.stack([-tangent[:, 1], tangent[:, 0], np.zeros(n, np.float32)], 1)
        wave = rng.uniform(0.008, 0.035) * np.sin(TAU * rng.uniform(1.0, 2.6) * u + rng.uniform(0, TAU)) * np.sin(math.pi * u)
        path = path + across * wave[:, None]
        seg = np.linalg.norm(np.gradient(path, axis=0), axis=1)
        strength = FIBER_LIGHT * rng.uniform(0.15, 1.0) ** 1.6 * smoothstep(1.0, 0.75, u) * smoothstep(0.0, 0.1, u)
        color = rgb(FIBER_COLORS[rng.choice(len(FIBER_COLORS), p=FIBER_CHANCE)])
        start = rng.uniform(*FIBER_TIMES[0])
        length = rng.uniform(*FIBER_TIMES[1])
        return (path, color[None] * strength[:, None], seg * FIBER_WIDTH, u, *self._timed(n, start, length))


class Smoke:
    def __init__(self, x, y, aura):
        w1, w2 = fbm(x * 1.6, y * 1.6, 4, 21), fbm(x * 1.6 + 5.2, y * 1.6 + 1.3, 4, 23)
        self.n0 = fbm(x * 1.8 + 1.4 * w1, y * 0.7 + 1.2 * w2, 5, 25)
        self.n1 = fbm(x * 2.4 + 1.6 * w2, y * 0.55 - 0.8 * w1, 4, 29)
        self.q1, self.q2 = fbm(x * 2.0, y * 2.0, 3, 31) - 0.5, fbm(x * 2.0 + 3.3, y * 2.0, 3, 37) - 0.5
        self.r0, self.r1 = fbm(x * 3.0 + 2.0 * w2, y * 2.4, 3, 45), fbm(x * 3.6, y * 3.0 + 2.0 * w1, 3, 47)
        density = smoothstep(*SMOKE_COVER, fbm(x * 1.1 + 0.6 * w1, y * 0.8, 4, 41))
        envelope = SMOKE_AURA * aura ** 0.8 * smoothstep(1.95, 1.40, y) + SMOKE_TOP * smoothstep(0.50, 0.0, y)
        self.strength = (SMOKE_LIGHT * density * envelope).astype(np.float32)
        tint = fbm(x * 2.0 + 9.0, y * 2.0, 3, 43)
        self.color = mix(rgb(SMOKE_COPPER), rgb(SMOKE_ROSE), smoothstep(0.35, 0.65, tint)) / 255.0
        self.crest = rgb(SMOKE_CREST) / 255.0 - self.color
        self.delay = SMOKE_TIMES[1] * np.clip((HALF * 2 - y) / (HALF * 2), 0, 1)

    def light(self, seconds: float, phase: float) -> np.ndarray:
        c, s = math.cos(phase), math.sin(phase)
        a = TAU * SMOKE_LINES[0] * self.n0 + 1.2 * (self.q1 * c + self.q2 * s) - phase
        b = TAU * SMOKE_LINES[1] * self.n1 + 0.8 * (self.q2 * c - self.q1 * s) - 2 * phase
        gate_a = smoothstep(0.25, 0.95, 0.5 + 0.5 * np.cos(TAU * 2 * self.r0 + phase))
        gate_b = smoothstep(0.25, 0.95, 0.5 + 0.5 * np.cos(TAU * 2 * self.r1 - phase))
        wave = 0.5 + 0.5 * np.cos(a)
        veil = (0.5 + 0.5 * gate_a) * smoothstep(0.50, 0.95, wave)
        edge = (0.3 + 0.7 * gate_a) * np.exp(-((wave - 0.55) / 0.07) ** 2)
        wisp = (0.2 + 0.8 * veil) * gate_b * spike(0.5 + 0.5 * np.cos(b), SMOKE_SHARPNESS)
        strength = self.strength * (SMOKE_VEIL * veil + SMOKE_EDGE * edge + SMOKE_WISP * wisp + SMOKE_HAZE)
        wisp = edge + wisp
        if seconds < SMOKE_TIMES[0] + SMOKE_TIMES[1] + SMOKE_TIMES[2]:
            strength = strength * smoothstep(0.0, SMOKE_TIMES[2], seconds - SMOKE_TIMES[0] - self.delay)
        return (self.color + self.crest * np.minimum(0.8 * wisp, 0.6)[:, None]) * strength[:, None]


class Scene:
    def __init__(self, width: int, height: int, cell_w: int, cell_h: int):
        self.cols, self.rows = width // cell_w, height // cell_h
        self.count = self.cols * self.rows
        self.unit = (cell_w / width, cell_h / width)
        self.cell_area = self.unit[0] * self.unit[1] * VIEW_WIDTH ** 2
        rng = np.random.default_rng(SEED)
        detail = float(np.clip(math.sqrt(DETAIL_CELL / self.cell_area), 0.45, 1.5))
        self.lilies = [Lily(spec, rng, detail) for spec in LILIES]
        self.bud = Bud(rng, detail)
        self.green = Greenery(rng, detail)
        self.pivot = world(*FIBER_ROOT)
        for lily in self.lilies:
            lily.paint = lily.color * (lily.area / self.cell_area)[:, None]
            lily.line_paint = lily.line_color / self.cell_area
        self.bud_paint = self.bud.color * (self.bud.area / self.cell_area)[:, None]
        self.green_paint = self.green.color * (self.green.area / self.cell_area)[:, None]
        sx = (np.arange(self.cols) + 0.5) * self.unit[0]
        sy = (np.arange(self.rows) + 0.5) * self.unit[1]
        x, y = np.meshgrid(0.5 + (sx - 0.5) * VIEW_WIDTH, HALF + (sy - HALF) * VIEW_WIDTH)
        self.smoke = Smoke(x.ravel(), y.ravel(), self._aura())
        picks = (rng.random((SPARKLES, len(self.lilies))) * [len(l.s) for l in self.lilies]).astype(np.int64)
        self.sparkles = [(np.flatnonzero(rng.random(SPARKLES) < 0.5 + 0.5 * (i == 0)), picks[:, i]) for i in range(len(self.lilies))]
        self.spark_rate = rng.integers(1, 4, SPARKLES)
        self.spark_offset = rng.uniform(0, TAU, SPARKLES)
        self.spark_start = rng.uniform(*SPARKLE_TIMES, SPARKLES)
        dust = np.random.default_rng(SEED + 7)
        home = np.array([lily.center for lily in self.lilies] + [self.bud.base], np.float32)
        self.glitter_pos = home[dust.integers(0, len(home), GLITTER)] + dust.normal(0, GLITTER_SPREAD, (GLITTER, 3)).astype(np.float32) * [1.0, 1.2, 0.3]
        self.glitter_rate = dust.integers(1, 4, GLITTER)
        self.glitter_offset = dust.uniform(0, TAU, GLITTER)
        self.glitter_start = dust.uniform(*SPARKLE_TIMES, GLITTER)
        self.batch: list = []

    def _aura(self) -> np.ndarray:
        light = np.zeros(self.count, np.float32)
        for lily in self.lilies:
            cell, ok = self._cells(lily.local(1.0) @ lily.frame + lily.center)
            light += np.bincount(cell[ok], lily.area[ok], self.count)
        cell, ok = self._cells(self.bud.pos + self.bud.base)
        light += np.bincount(cell[ok], self.bud.area[ok], self.count)
        aura = soft_glow(light.reshape(self.rows, self.cols), max(2, round(SMOKE_REACH / self.unit[0])))
        peak = float(np.percentile(aura, 99.5))
        if peak <= 1e-8:
            return np.zeros(self.count, np.float32)
        return np.sqrt(np.clip(aura / peak, 0, 1)).ravel()

    def _cells(self, pos: np.ndarray):
        col = np.floor((0.5 + pos[:, 0] / VIEW_WIDTH) / self.unit[0]).astype(np.int64)
        row = np.floor((HALF - pos[:, 1] / VIEW_WIDTH) / self.unit[1]).astype(np.int64)
        ok = (col >= 0) & (col < self.cols) & (row >= 0) & (row < self.rows)
        return row * self.cols + col, ok

    def _splat(self, pos: np.ndarray, paint: np.ndarray, group: int) -> None:
        self.batch.append((pos, paint, np.full(len(pos), group * self.count, np.int64)))

    def _flush(self, smoke: np.ndarray):
        pos, paint, group = (np.concatenate(p) for p in zip(*self.batch))
        cell, ok = self._cells(pos)
        cell[~ok] = self.count
        light = smoke.T.copy()
        for c in range(3):
            light[c] += np.bincount(cell, paint[:, c], self.count + 1)[:-1]
        cell[~ok] = -1
        groups = np.bincount(np.where(ok, cell + group, 4 * self.count), paint @ LUMA, 4 * self.count + 1)[:-1].reshape(4, self.count)
        groups[SMOKE_M] += smoke @ LUMA
        grid = light.reshape(3, self.rows, self.cols)
        soft = box_blur(box_blur(grid, 1, 1), 1, 2)
        light = (grid + SMOOTHING * (soft - grid)).reshape(3, -1)
        return tone(light.T), np.argmax(groups, axis=0).astype(np.int64)

    def render(self, seconds: float):
        phase = TAU * (seconds - INTRO_SECONDS) / LOOP_SECONDS
        turn = rotation((0, 0, 1), math.radians(ROLL) * math.sin(phase + 0.9)) @ rotation((0, 1, 0), math.radians(SWAY) * math.sin(phase))
        self.batch = []
        self._greenery(seconds, turn)
        self._bud(seconds, phase, turn)
        opaque, sparks, blooms, glows = [], [], [], []
        for i, lily in enumerate(self.lilies):
            fill, bloom, glow = lily.state(seconds, phase)
            blooms.append(bloom)
            glows.append(glow * min(1.0, max(fill, 0.0)))
            if fill <= 0:
                continue
            matrix, origin = lily.placement(phase, turn, self.pivot)
            pos = lily.local(bloom) @ matrix + origin
            light = glow * (0.30 + 0.70 * bloom ** 2) * (1 + CAUSTIC * spike(0.5 + 0.5 * np.cos(TAU * 4 * lily.shimmer - phase), CAUSTIC_SHARPNESS))
            if fill < 1.6:
                light = light * (smoothstep(lily.s, lily.s + 0.15, fill) + FILL_HEAD * np.exp(-((fill - lily.s - 0.08) / 0.07) ** 2))
            self._splat(pos, lily.paint * light[:, None], PETAL_M)
            grow = 0.35 + 0.65 * bloom
            scale = np.float32(grow * lily.size)
            self._splat((lily.line_pos * scale) @ matrix + origin, lily.line_paint * min(1.0, max(fill - 0.2, 0.0)) * glow, FILAMENT_M)
            if bloom > 0.55:
                opaque.append(self._anthers(lily, scale, matrix, origin, float(smoothstep(0.55, 0.9, bloom))))
            chosen, index = self.sparkles[i]
            sparks.append((pos[index[chosen]], chosen))
        color, kind = self._flush(self.smoke.light(seconds, phase))
        for cell, shade, part, alpha in opaque:
            if len(cell) == 0:
                continueunder = color[cell] @ LUMA
            lift = np.clip(ANTHER_LIFT * under / np.maximum(shade @ LUMA, 1.0), 1.0, 2.2)
            target = np.minimum(shade * np.where(part == ANTHER_M, lift, 1.0)[:, None], 255)
            color[cell] = color[cell] + alpha[:, None] * (target - color[cell])
            kind[cell] = np.where(alpha > 0.35, part, kind[cell])
        self._sparkle(color, kind, sparks, seconds, phase)
        self._glitter(color, kind, seconds, phase)
        neon = mix(color, rgb(NEON_GLOW) * (color @ LUMA / 255.0)[:, None], NEON_SHARE)
        emit = neon * np.array(KIND_GLOW, np.float32)[kind][:, None]
        return (color.reshape(self.rows, self.cols, 3), kind.reshape(self.rows, self.cols), emit.reshape(self.rows, self.cols, 3),
                float(np.mean(blooms)), float(np.mean(glows)))

    def _greenery(self, seconds: float, turn: np.ndarray) -> None:
        g = self.green
        pos = (g.pos - self.pivot) @ turn.T + self.pivot
        paint = self.green_paint
        if seconds < INTRO_SECONDS:
            front = (seconds - g.start) / g.length * 1.15
            paint = paint * (smoothstep(g.u, g.u + 0.08, front) + 2.0 * FILL_HEAD * np.exp(-((front - g.u - 0.05) / 0.04) ** 2))[:, None]
        self._splat(pos, paint, GREEN_M)

    def _bud(self, seconds: float, phase: float, turn: np.ndarray) -> None:
        t0, t1 = BUD_TIMES
        fill = (seconds - t0) / (t1 - t0) * 1.2
        if fill <= 0:
            return
        matrix, origin = self.bud.placement(phase, turn, self.pivot)
        light = 1 + GLOW_BREATH * math.sin(phase + self.bud.offset)
        paint = self.bud_paint * light
        if fill < 1.5:
            paint = paint * (smoothstep(self.bud.s, self.bud.s + 0.12, fill) + FILL_HEAD * np.exp(-((fill - self.bud.s - 0.06) / 0.06) ** 2))[:, None]
        self._splat(self.bud.pos @ matrix + origin, paint, PETAL_M)

    def _anthers(self, lily: Lily, scale, matrix, origin, fade: float):
        pos = (lily.anther_pos * scale) @ matrix + origin
        normal = lily.anther_nrm @ matrix
        cell, ok = self._cells(pos)
        if not ok.any():
            return (np.empty(0, np.int64), np.empty((0, 3), np.float32),
                    np.empty(0, lily.anther_kind.dtype), np.empty(0, np.float32))
        shade = 0.25 + 0.75 * np.clip(normal @ LIGHT_DIR, 0, 1)
        dark, bright = lily.anther_colors
        kind = lily.anther_kind
        color = np.select([(kind == STIGMA_M)[:, None], (kind == FILAMENT_M)[:, None], (kind == PISTIL_M)[:, None]],
                          [rgb(STIGMA_COLOR) * (0.55 + 0.45 * shade)[:, None], rgb(FILAMENT_COLOR), rgb(PISTIL_COLOR)],
                          mix(dark, bright, shade))
        order = np.lexsort((pos[ok, 2], cell[ok]))
        cell, color, part = cell[ok][order], color[ok][order], lily.anther_kind[ok][order]
        last = np.flatnonzero(np.append(cell[1:] != cell[:-1], True))
        count = np.diff(np.append(-1, last))
        cover = np.clip(count / max(1.0, float(np.percentile(count, 70))), 0.3, 1.0)
        soft = (part[last] == ANTHER_M) | (part[last] == STIGMA_M)
        alpha = fade * np.where(soft, ANTHER_BLEND * cover, 1.0)
        return cell[last], color[last], part[last], alpha.astype(np.float32)

    def _sparkle(self, color, kind, sparks, seconds: float, phase: float) -> None:
        for pos, chosen in sparks:
            twinkle = smoothstep(0.6, 1.0, 0.5 + 0.5 * np.sin(self.spark_rate[chosen] * phase + self.spark_offset[chosen]))
            twinkle = twinkle * smoothstep(self.spark_start[chosen], self.spark_start[chosen] + 0.3, seconds)
            self._star(color, kind, pos, twinkle)

    def _glitter(self, color, kind, seconds: float, phase: float) -> None:
        twinkle = smoothstep(0.55, 1.0, 0.5 + 0.5 * np.sin(self.glitter_rate * phase + self.glitter_offset))
        twinkle = twinkle * smoothstep(self.glitter_start, self.glitter_start + 0.3, seconds)
        drift = 0.012 * np.stack([np.sin(phase + self.glitter_offset), np.cos(phase + 2 * self.glitter_offset), 0 * self.glitter_offset], 1)
        self._star(color, kind, self.glitter_pos + drift.astype(np.float32), twinkle)

    def _star(self, color, kind, pos, twinkle) -> None:
        cell, ok = self._cells(pos)
        ok &= twinkle > 0.05
        cell, twinkle = cell[ok], twinkle[ok]
        col = cell % self.cols
        row = cell // self.cols
        arms = [(0, 0, 1.0)] + [(dx * reach, dy * reach, SPARK_ARM ** reach) for reach in (1, 2) for dx, dy in ((1, 0), (-1, 0), (0, 1), (0, -1))]
        for dx, dy, weight in arms:
            inside = (col + dx >= 0) & (col + dx < self.cols) & (row + dy >= 0) & (row + dy < self.rows)
            target = cell[inside] + dy * self.cols + dx
            spark = rgb(SPARK_COLOR) * (weight * twinkle[inside])[:, None]
            brighter = spark @ LUMA > color[target] @ LUMA
            color[target[brighter]] = np.maximum(color[target[brighter]], spark[brighter])
            kind[target[brighter]] = SPARK_M


# ================================================================ çizim
def load_font(size: int, bold: bool = False) -> pygame.font.Font:
    return pygame.font.Font(pygame.font.match_font(FONT_NAMES, bold=bold), size)


class Painter:
    def __init__(self, width: int, height: int):
        self.k = width / WIDTH
        self.size = (width, height)
        self.canvas = pygame.Surface(self.size, 0, 32)
        size = max(MIN_CHAR_SIZE, round(CHAR_SIZE * self.k))
        font = load_font(size, BOLD)
        self.cell_w = font.size("0")[0]
        self.cell_h = max(1, round(size * LINE_HEIGHT))
        self.hud_font = load_font(max(11, round(HUD_SIZE * self.k)))
        self.scene = Scene(width, height, self.cell_w, self.cell_h)
        self.grid_size = (self.scene.cols * self.cell_w, self.scene.rows * self.cell_h)
        self.mask = pygame.Surface(self.grid_size, 0, 32)
        self._build_atlas(font)

    def _build_atlas(self, font: pygame.font.Font) -> None:
        chars = sorted(set(" " + "".join(RAMPS)))
        self.blank = chars.index(" ")
        self.atlas = np.zeros((len(chars), self.cell_w, self.cell_h), np.uint32)
        for i, ch in enumerate(chars):
            cell = pygame.Surface((self.cell_w, self.cell_h), 0, 32)
            glyph = font.render(ch, True, (255, 255, 255))
            cell.blit(glyph, (0, (self.cell_h - glyph.get_height()) // 2))
            ink = pygame.surfarray.array3d(cell)[:, :, 0] / 255.0
            fill = 0.0 if ch == " " else CELL_FILL
            self.atlas[i] = np.rint(255 * (fill + (1 - fill) * ink)).astype(np.uint32) * 0x010101
        self.ramp_len = np.array([len(r) for r in RAMPS])
        self.ramps = np.zeros((len(RAMPS), self.ramp_len.max()), np.int64)
        for i, ramp in enumerate(RAMPS):
            self.ramps[i, :len(ramp)] = [chars.index(c) for c in ramp]

    def draw(self, seconds: float) -> pygame.Surface:
        color, kind, emit, bloom, glow = self.scene.render(seconds)
        color = np.clip(color * BRIGHTNESS, 0, 255)
        light = color @ LUMA
        level = np.clip(light / 255.0 * CHAR_GAIN, 0, 0.999)
        char = self.ramps[kind, (level * self.ramp_len[kind]).astype(np.int64)]
        char[light < 7] = self.blank
        pixels = self.atlas[char.T].transpose(0, 2, 1, 3).reshape(self.grid_size)
        pygame.surfarray.blit_array(self.mask, pixels)
        tint = pygame.surfarray.make_surface(color.astype(np.uint8).transpose(1, 0, 2))
        tint = pygame.transform.scale(tint, self.grid_size).convert(self.mask)
        self.mask.blit(tint, (0, 0), special_flags=pygame.BLEND_RGB_MULT)
        self.canvas.fill(BACKGROUND)
        self.canvas.blit(self._glow(emit), (0, 0))
        self.canvas.blit(self.mask, (0, 0), special_flags=pygame.BLEND_RGB_MAX)
        self._draw_hud(bloom, min(glow, 1.0), int((char != self.blank).sum()))
        return self.canvas

    def _glow(self, emit: np.ndarray) -> pygame.Surface:
        emit = emit.astype(np.float32)
        rows, cols = emit.shape[0] // 2 * 2, emit.shape[1] // 2 * 2
        half = emit[:rows, :cols].reshape(rows // 2, 2, cols // 2, 2, 3).mean(axis=(1, 3))
        wide = sum(gain * soft_glow(half, max(1, radius // 2)) for radius, gain in zip(GLOW_RADII[1:], GLOW_GAINS[1:]))
        light = GLOW_GAINS[0] * soft_glow(emit, GLOW_RADII[0])
        light[:rows, :cols] += np.repeat(np.repeat(wide, 2, axis=0), 2, axis=1)
        image = np.clip(rgb(BACKGROUND) + light, 0, 255).astype(np.uint8).transpose(1, 0, 2)
        return pygame.transform.smoothscale(pygame.surfarray.make_surface(image), self.grid_size)

    def _draw_hud(self, bloom: float, glow: float, letters: int) -> None:
        font, margin = self.hud_font, round(HUD_MARGIN * self.k)
        line = round(font.get_linesize() * 1.25)
        lines = ((USERNAME, HUD_COLOR),
                 (f"bloom {bloom:4.0%}   glow {glow:4.0%}", HUD_DIM),
                 (f"letters {letters:,}", HUD_DIM))
        top = self.size[1] - margin - line * len(lines)
        shadow = max(1, round(2 * self.k))
        for i, (s, color) in enumerate(lines):
            self.canvas.blit(font.render(s, True, BACKGROUND), (margin + shadow, top + i * line + shadow))
            self.canvas.blit(font.render(s, True, color), (margin, top + i * line))

class Exporter:
    MODES = {
        "lossless": ("libx264rgb", "rgb24", ["-qp", "0", "-preset", "veryfast"]),
        "social": ("libx264", "yuv420p",
                   ["-crf", "20", "-preset", "medium", "-movflags", "+faststart"]),
    }

    def __init__(self, mode: str):
        import imageio.v2 as imageio
        codec, pixfmt, params = self.MODES[mode]
        self.total = round((INTRO_SECONDS + LOOP_SECONDS) * FPS)
        self.index = 0
        script = Path(__file__).resolve()
        suffix = "" if mode == "social" else f"_{mode}"
        base = script.parents[1] if len(script.parents) > 1 else script.parent
        folder = base / VIDEO_FOLDER
        folder.mkdir(exist_ok=True)
        self.path = folder / f"{script.stem}{suffix}.mp4"
        self.temp = self.path.with_suffix(".part.mp4")
        self.writer = imageio.get_writer(str(self.temp), fps=FPS, codec=codec, quality=None,
                                         pixelformat=pixfmt, macro_block_size=2,
                                         ffmpeg_params=params)

    def step(self, painter: Painter) -> bool:
        canvas = painter.draw(self.index / FPS)
        self.writer.append_data(pygame.surfarray.array3d(canvas).swapaxes(0, 1).copy())
        self.index += 1
        if self.index < self.total:
            return False
        self.writer.close()
        self.temp.replace(self.path)
        return True

    def cancel(self) -> None:
        try:
            self.writer.close()
        except Exception:
            pass
        self.temp.unlink(missing_ok=True)


def start_export(mode: str) -> Exporter | None:
    try:
        return Exporter(mode)
    except ImportError:
        print('Video kaydı için: py -m pip install "imageio[ffmpeg]"')
    except Exception as err:
        print(f"Kayıt başlatılamadı: {err}")
    return None


def open_window(width: int, height: int) -> pygame.Surface:
    desk_w, desk_h = pygame.display.get_desktop_sizes()[0]
    fit = min(1.0, desk_w * 0.95 / width, desk_h * 0.88 / height)
    return pygame.display.set_mode((round(width * fit), round(height * fit)), pygame.RESIZABLE)


def fit_size(window: pygame.Surface, width: int, height: int) -> tuple[int, int]:
    w, h = window.get_size()
    fit = max(min(w / width, h / height), 160 / width)
    return round(width * fit), round(height * fit)


def present(window: pygame.Surface, canvas: pygame.Surface, size: tuple[int, int]) -> None:
    if canvas.get_size() != size:
        canvas = pygame.transform.smoothscale(canvas, size)
    w, h = window.get_size()
    window.fill(BACKGROUND)
    window.blit(canvas, ((w - size[0]) // 2, (h - size[1]) // 2))
    pygame.display.flip()


def run_interactive(width: int, height: int) -> None:
    window = open_window(width, height)
    title = Path(__file__).name
    pygame.display.set_caption(title)
    painter = Painter(*fit_size(window, width, height))
    export_painter: Painter | None = None
    clock = pygame.time.Clock()
    seconds, paused = 0.0, False
    exporter: Exporter | None = None
    pending: tuple[int, int] | None = None
    pending_since = 0.0
    clock.tick()

    try:
        while True:
            for event in pygame.event.get():
                escape = event.type == pygame.KEYDOWN and event.key == pygame.K_ESCAPE
                if event.type == pygame.QUIT or (escape and exporter is None):
                    return
                if event.type != pygame.KEYDOWN:
                    continue
                if escape:
                    exporter.cancel()
                    exporter = None
                    pygame.display.set_caption(f"{title} - kayıt iptal edildi")
                elif exporter is None:
                    if event.key == pygame.K_SPACE:
                        paused = not paused
                    elif event.key == pygame.K_r:
                        seconds = 0.0
                    elif event.key == pygame.K_s:
                        exporter = start_export("social" if event.mod & pygame.KMOD_SHIFT else "lossless")
                        if exporter is None:
                            pygame.display.set_caption(f"{title} - kayıt başlatılamadı (terminale bakın)")

            size = fit_size(window, width, height)
            if exporter:
                export_painter = export_painter or Painter(width, height)
                done = exporter.step(export_painter)
                pygame.display.set_caption(f"{title} - kayıt {exporter.index}/{exporter.total}")
                if done:
                    print(f"Kaydedildi: {exporter.path}")
                    pygame.display.set_caption(f"{title} - kaydedildi: {exporter.path.name}")
                    exporter = None
                present(window, export_painter.canvas, size)
                clock.tick()
                continue

            dt = min(clock.tick(FPS) / 1000.0, 0.1)
            if not paused:
                seconds += dt
            if painter.size != size:
                now = time.monotonic()
                if size != pending:
                    pending, pending_since = size, now
                elif now - pending_since > 0.25:
                    painter = Painter(*size)
                    pending = None
            else:
                pending = None
            present(window, painter.draw(seconds), size)
    finally:
        if exporter:
            exporter.cancel()


def run_export(width: int, height: int, mode: str) -> None:
    pygame.display.set_mode((1, 1), pygame.HIDDEN)
    exporter = start_export(mode)
    if exporter is None:
        raise SystemExit(1)
    try:
        painter = Painter(width, height)
        while not exporter.step(painter):
            print(f"\rkare {exporter.index}/{exporter.total}", end="", flush=True)
    except BaseException:
        exporter.cancel()
        raise
    print(f"\nKaydedildi: {exporter.path}")


def main() -> None:
    parser = argparse.ArgumentParser(description="Duman içinde camdan ışıyan pembe lilyumlar")
    parser.add_argument("--scale", type=float, default=VIDEO_SCALE, help="tuval ölçeği (2 = 4K)")
    parser.add_argument("--export", choices=tuple(Exporter.MODES), help="tam döngüyü kaydet ve çık")
    args = parser.parse_args()
    if not 0.2 <= args.scale <= 4.0:
        parser.error("--scale 0.2 ile 4 arasında olmalı")
    width, height = (2 * round(v * args.scale / 2) for v in (WIDTH, HEIGHT))

    os.environ.setdefault("SDL_WINDOWS_DPI_AWARENESS", "permonitorv2")
    pygame.init()
    try:
        if args.export:
            run_export(width, height, args.export)
        else:
            run_interactive(width, height)
    finally:
        pygame.quit()


if __name__ == "__main__":
    main()
