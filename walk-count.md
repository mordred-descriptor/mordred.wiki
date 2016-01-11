Molecular Walk Count(common)
==
$$
MWC_0 = N_{atoms}
MWC_1 = \sum_i \sum_j A_{ij} / 2
MWC_n = log(\sum_i \sum_j A^n_{ij} + 1)

TMWC = \sum^10_{i = 0} MWC_i
$$

Self-returning Molecular Walk Count
==
dragon
--
SRC_1 = N_{atoms}
SRC_n = trace(A^n}

padel
--
SRC_n = log(1 + trace(A^n))
TSRC = log(1 + \sum^10_{n = 1} trace(A^n))

mordred
--
SRC_0 = N_{atoms}
SRC_n = log(1 + trace(A^n))
TSRC = \sum^10_{i = 0} SRC_i