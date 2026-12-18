# O star + white dwarf binary (MESA 25.12.1)

Two independent MESA `star` simulations, one for each star. Each one
evolves its own star in full and treats the other star as a companion,
with the companion's effects on it written into its `run_star_extras.f90`.

```
o_star_wd_binary/
├── inlist_binary_params     the binary: period, masses, accretion, irradiation, switches
├── shared/binary_physics.inc  Kepler orbit, Roche lobe, wind speed, BHL accretion,
│                             WD radius, Zahn tides (used by both simulations)
├── o_star/                  the O star; the WD is a point-mass companion
├── white_dwarf/             the WD; the O star is the companion
├── run_binary.zsh           build and run both
└── plot_binary.py           one figure with both stars and their effects on each other
```

## Default system

| | |
|---|---|
| O star | 30 Msun at ZAMS, Z = 0.02, from the pre-main sequence |
| White dwarf | 1.0 Msun CO WD with a thin H layer (`co_wd_1.00M.mod`, from MESA's `make_co_wd`) |
| Orbit | circular, P = 20 d at O-star ZAMS → a ≈ 100 Rsun, O-star Roche lobe ≈ 66 Rsun |

Change any of these in `inlist_binary_params`. If you change the WD mass
`x_ctrl(2)`, also set `new_mass` in `white_dwarf/inlist_project` to the same value.

## How to run

```zsh
cd $MESA_DIR/star/o_star_wd_binary
./run_binary.zsh                # coupled: O star first, then the WD follows the O-star track
./run_binary.zsh independent    # both at once; the WD sees a constant O star
./run_binary.zsh o_star         # one simulation only (also: white_dwarf)
./run_binary.zsh build          # compile only
./run_binary.zsh clean          # remove builds and output
python3 plot_binary.py          # -> binary_summary.png
```

Each directory also works as a normal MESA work directory with its own
zsh scripts: `./clean`, `./mk`, `./rn`, and `./re [photo]` to restart.

When a run ends, its pgstar windows stay open and MESA waits for RETURN
in the terminal (`pause_before_terminate = .true.` in each
`inlist_project`; set it to `.false.` for unattended runs). In coupled
mode, RETURN after the O star closes its windows and starts the white
dwarf. In independent mode, one RETURN closes both once both have stopped.

The binary uses one clock: **t = 0 is the O-star ZAMS**. The O star starts
on the pre-main sequence, where it is hundreds of Rsun across, so its
binary physics switches on only when L_nuc/L ≥ 0.99. The WD run starts at
age 0 (the same moment) and stops where the O-star track ends.

## Simulation 1: `o_star/`, and what the white dwarf does to it

| Effect | How it is modelled | History columns |
|---|---|---|
| Orbit | The O-star wind is fast and isotropic (Jeans mode), so a·M_tot stays constant, with M_tot including the mass the WD captures. The orbit widens as the O star loses mass. | `sep_Rsun`, `P_orb_days`, `M_WD` |
| Roche lobe | Eggleton (1983) R_L for q = M_O/M_WD. **The run stops when R ≥ R_L** (`x_logical_ctrl(1)`), because a single-star model cannot follow mass transfer. | `RL_Rsun`, `R_div_RL` |
| Irradiation | The WD shines with its own luminosity (`x_ctrl(9)`) plus its accretion luminosity L_acc = G M_WD Ṁ_acc / R_WD (Nauenberg radius). That flux, L/(4πa²), heats the O star's outer 10 g/cm² through MESA's `irradiation_flux`. | `log_L_acc_WD`, `log_F_irr_from_WD`, `log_F_irr_div_F_surf`; profile `irradiation_heat_from_WD` |
| Tides | Zahn radiative-damping synchronisation and circularisation timescales (Hurley+2002 form), for diagnosis only. Optional tidally enhanced wind (Tout & Eggleton 1988), `x_ctrl(8)`, off by default. | `log_t_sync_yr`, `log_t_circ_yr`, `wind_enhance_factor` |
| Wind seen by the WD | v_∞ = f·v_esc,eff with Lamers+1995 bi-stability ratios (2.6 / 1.3 / 0.7), Bondi-Hoyle-Lyttleton capture (Hurley+2002 eq. 6, α = 1.5). | `v_wind_kms`, `log_Mdot_wind`, `log_Mdot_acc_WD` |

The O-star run also writes `o_star/LOGS/companion_track.dat`: age since
ZAMS, mass, L, R, Teff, wind rate and speed, separation, surface X and Y.
This file is what the WD simulation reads.

The O star uses Dutch winds (Vink above 10⁴ K, de Jager below), exponential
core overshoot (f = 0.016) and MLT++. It stops at core-He depletion or at
the onset of Roche-lobe overflow, whichever comes first.

## Simulation 2: `white_dwarf/`, and what the O star does to it

| Effect | How it is modelled | History columns |
|---|---|---|
| Wind accretion | The same BHL prescription, using the WD's own evolving mass, sets MESA's `mass_change` every step. The accreted gas has the O star's current surface X and Y (metals GS98), so CNO-processed wind shows up when the O star exposes it. | `log_Mdot_acc`, `accreted_mass`, `log_L_acc`, `v_wind_kms`, `v_orb_kms` |
| Irradiation | The O star's flux at the WD, (1−albedo)·L_O/(4πa²), heats the WD's outer 10 g/cm² through `irradiation_flux`. | `log_F_irr`, `log_F_irr_div_F_surf`, `T_irr_eq`, `log_L_irr_absorbed`; profile `irradiation_heat_from_O_star` |
| Companion state | In coupled mode, interpolated from the O-star track. In independent mode, constant values from `x_ctrl(10:16)`. | `comp_M`, `comp_log_L`, `comp_R`, `comp_Teff`, `sep_Rsun`, `companion_from_track` |

The WD uses the `cno_extras.net` network so that the accreted hydrogen can
burn, and it limits its timestep to 10⁴ yr so it can follow the O star's
fast post-main-sequence changes.

## What to expect

O-star winds are fast (2000–3000 km/s), so the WD captures only about
10⁻¹³–10⁻¹² Msun/yr while the O star is on the main sequence. That is far
too little for a nova or for steady burning. Capture rises sharply once the
O star cools and its wind slows. Irradiation by a 10⁵ Lsun O star at 100 Rsun
gives the WD a surface equilibrium temperature of about 10⁴ K. The WD's
effect on the O star is mostly through the orbit and the Roche lobe, which
end the run at the onset of mass transfer. The WD's light is negligible
next to the O star's own flux, and the history shows by how much.

## Limits

- The orbit is circular and the tides are diagnostic only: there is no spin evolution, and rotation is off.
- After the O star fills its Roche lobe, continue with MESA's `binary/` module (for example `binary/test_suite/star_plus_point_mass`).
- In the O-star run the WD's own luminosity is a constant (`x_ctrl(9)`), not taken from the WD run.
- The coupling runs one way in time: the WD reads the O-star track, and the O star uses the analytic WD.
- The system's formation history is not modelled. The WD's progenitor must have evolved first, so the O star was probably spun up and enriched by earlier mass transfer.
