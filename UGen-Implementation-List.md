#### AudioIn.sc
- [ ] SoundIn
- [ ] AudioIn

#### BEQSuite.sc
- [ ] BEQSuite
- [ ] BLowPass
- [ ] BHiPass
- [ ] BAllPass
- [ ] BBandPass
- [ ] BBandStop
- [ ] BPeakEQ
- [ ] BLowShelf
- [ ] BHiShelf
- [ ] BLowPass4
- [ ] BHiPass4

#### BasicOpsUGen.sc
- [ ] BasicOpUGen
- [x] UnaryOpUGen
- [x] BinaryOpUGen
- [x] MulAdd
- [x] Sum3
- [x] Sum4

#### BufIO.sc
- [ ] PlayBuf
- [ ] TGrains
- [ ] SimpleLoopBuf
- [ ] BufRd
- [ ] BufWr
- [ ] RecordBuf
- [ ] ScopeOut
- [ ] ScopeOut2
- [ ] Tap
- [ ] LocalBuf
- [ ] MaxLocalBufs
- [ ] SetBuf
- [ ] ClearBuf

#### Chaos.sc
- [ ] ChaosGen
- [ ] QuadN
- [ ] QuadL
- [ ] QuadC
- [ ] CuspN
- [ ] CuspL
- [ ] GbmanN
- [ ] GbmanL
- [ ] HenonN
- [ ] HenonL
- [ ] HenonC
- [ ] LatoocarfianN
- [ ] LatoocarfianL
- [ ] LatoocarfianC
- [ ] LinCongN
- [ ] LinCongL
- [ ] LinCongC
- [ ] StandardN
- [ ] StandardL
- [ ] FBSineN
- [ ] FBSineL
- [ ] FBSineC
- [ ] LorenzL

#### CheckBadValues.sc
- [ ] CheckBadValues

#### Compander.sc
- [x] Amplitude
- [x] Compander
- [x] CompanderD
- [x] Normalizer
- [x] Limiter

#### DelayWr.sc
- [ ] PingPong
- [ ] DelayProcess

#### Delays.sc
- [x] Delay1
- [x] Delay2
- [x] DelayN
- [x] DelayL
- [x] DelayC
- [x] CombN
- [x] CombL
- [x] CombC
- [x] AllpassN
- [x] AllpassL
- [x] AllpassC
- [ ] BufDelayN
- [ ] BufDelayL
- [ ] BufDelayC
- [ ] BufCombN
- [ ] BufCombL
- [ ] BufCombC
- [ ] BufAllpassN
- [ ] BufAllpassL
- [ ] BufAllpassC
- [ ] GrainTap
- [ ] DelTapWr
- [ ] DelTapRd

#### Demand.sc
- [x] Demand
- [x] Duty
- [x] TDuty
- [ ] TDuty_old
- [ ] DemandEnvGen
- [ ] DUGen
- [x] Dseries
- [x] Dgeom
- [ ] Dbufrd
- [ ] Dbufwr
- [ ] ListDUGen
- [x] Dseq
- [x] Dser
- [x] Dshuf
- [x] Drand
- [x] Dxrand
- [x] Dwrand
- [x] Dswitch1
- [x] Dswitch
- [x] Dwhite
- [x] Diwhite
- [x] Dbrown
- [x] Dibrown
- [x] Dstutter
- [ ] Dconst
- [ ] Donce
- [x] Dreset
- [ ] Dpoll
- [ ] Dunique

#### DiskIO.sc
- [ ] DiskOut
- [ ] DiskIn
- [ ] VDiskIn

#### Env.sc
- [ ] Env

#### EnvGen.sc
- [ ] Done
- [ ] FreeSelf
- [ ] PauseSelf
- [ ] FreeSelfWhenDone
- [ ] PauseSelfWhenDone
- [ ] Pause
- [ ] Free
- [x] EnvGen
- [x] Linen

#### FFT.sc
- [ ] WidthFirstUGen
- [ ] FFT
- [ ] IFFT
- [ ] PV_MagAbove
- [ ] PV_MagBelow
- [ ] PV_MagClip
- [ ] PV_LocalMax
- [ ] PV_MagSmear
- [ ] PV_BinShift
- [ ] PV_MagShift
- [ ] PV_MagSquared
- [ ] PV_MagNoise
- [ ] PV_PhaseShift90
- [ ] PV_PhaseShift270
- [ ] PV_Conj
- [ ] PV_PhaseShift
- [ ] PV_BrickWall
- [ ] PV_BinWipe
- [ ] PV_MagMul
- [ ] PV_CopyPhase
- [ ] PV_Copy
- [ ] PV_Max
- [ ] PV_Min
- [ ] PV_Mul
- [ ] PV_Div
- [ ] PV_Add
- [ ] PV_MagDiv
- [ ] PV_RandComb
- [ ] PV_RectComb
- [ ] PV_RectComb2
- [ ] PV_RandWipe
- [ ] PV_Diffuser
- [ ] PV_MagFreeze
- [ ] PV_BinScramble
- [ ] FFTTrigger
- [ ] PV_OscBank
- [ ] PV_Scope
- [ ] PV_TimeAverageScope
- [ ] PV_MagAllTimeAverage
- [ ] PV_MagOnePole
- [ ] PV_MagPeakDecay
- [ ] PV_TimeSmear
- [ ] PV_LoBitEncoder

#### FFT2.sc
- [ ] PV_ConformalMap
- [ ] Convolution
- [ ] Convolution2
- [ ] Convolution2L
- [ ] StereoConvolution2L
- [ ] Convolution3
- [ ] PV_JensenAndersen
- [ ] PV_HainsworthFoote
- [ ] RunningSum

#### FFTUnpacking.sc
- [ ] Magical
- [ ] UnpackFFT
- [ ] Unpack1FFT
- [ ] PackFFT
- [ ] PV_ChainUGen

#### FSinOsc.sc
- [x] FSinOsc
- [x] Klang
- [x] Klank
- [x] _DynKlank_
- [x] _DynKlang_
- [x] Blip
- [x] Saw
- [x] Pulse

#### Filter.sc
- [ ] Filter
- [x] Resonz
- [x] OnePole
- [x] OneZero
- [x] TwoPole
- [x] TwoZero
- [x] APF
- [x] Integrator
- [x] Decay
- [x] Decay2
- [x] Lag
- [x] Lag2
- [x] Lag3
- [x] Ramp
- [x] LagUD
- [x] Lag2UD
- [x] Lag3UD
- [x] VarLag
- [x] LeakDC
- [x] RLPF
- [x] RHPF
- [x] LPF
- [x] HPF
- [x] BPF
- [x] BRF
- [x] MidEQ
- [x] LPZ1
- [x] HPZ1
- [x] Slope
- [x] _Changed_
- [x] LPZ2
- [x] HPZ2
- [x] BPZ2
- [x] BRZ2
- [ ] Median
- [x] Slew
- [x] FOS
- [x] SOS
- [x] Ringz
- [ ] Formlet
- [x] DetectSilence

#### FreeVerb.sc
- [x] FreeVerb
- [ ] FreeVerb2

#### GVerb.sc
- [ ] GVerb

#### Gendyn.sc
- [ ] Gendy1
- [ ] Gendy2
- [ ] Gendy3

#### GrainUGens.sc
- [ ] GrainSin
- [ ] GrainFM
- [ ] GrainBuf
- [ ] GrainIn
- [ ] Warp1

#### Hilbert.sc
- [ ] Hilbert
- [ ] HilbertFIR
- [ ] FreqShift

#### IEnvGen.sc
- [ ] IEnvGen

#### InOut.sc
- [ ] ControlName
- [x] Control
- [ ] AudioControl
- [x] TrigControl
- [x] LagControl
- [ ] AbstractIn
- [x] In
- [ ] LocalIn
- [ ] LagIn
- [ ] InFeedback
- [ ] InTrig
- [ ] AbstractOut
- [x] Out
- [x] ReplaceOut
- [x] OffsetOut
- [ ] LocalOut
- [x] XOut
- [ ] SharedOut
- [ ] SharedIn

#### InfoUGens.sc
- [ ] InfoUGenBase
- [ ] BufInfoUGenBase
- [x] SampleRate
- [x] SampleDur
- [x] RadiansPerSample
- [x] BlockSize
- [x] ControlRate
- [x] ControlDur
- [x] SubsampleOffset
- [x] NumOutputBuses
- [x] NumInputBuses
- [x] NumAudioBuses
- [x] NumControlBuses
- [ ] NumBuffers
- [ ] NodeID
- [ ] NumRunningSynths
- [ ] BufSampleRate
- [ ] BufRateScale
- [ ] BufFrames
- [ ] BufSamples
- [ ] BufDur
- [ ] BufChannels

#### InterplEnv.sc
- [ ] InterplEnv
- [ ] InterplXYC
- [ ] InterplPairs
- [ ] InterplChord

#### Line.sc
- [x] Line
- [x] XLine
- [x] LinExp
- [x] LinLin
- [x] AmpComp
- [x] AmpCompA
- [x] K2A
- [x] A2K
- [x] T2K
- [x] T2A
- [x] DC
- [x] _Silent_

#### MacUGens.sc
- [x] MouseX
- [x] MouseY
- [x] MouseButton
- [x] KeyState

#### MachineListening.sc
- [ ] BeatTrack
- [ ] Loudness
- [ ] Onsets
- [ ] KeyTrack
- [ ] MFCC
- [ ] BeatTrack2
- [ ] SpecFlatness
- [ ] SpecPcile
- [ ] SpecCentroid

#### Mix.sc
- [x] _Mix_
- [x] _NumChannels_

#### MoogFF.sc
- [ ] MoogFF

#### Noise.sc
- [ ] RandSeed
- [ ] RandID
- [x] Rand
- [x] IRand
- [x] TRand
- [x] TIRand
- [x] LinRand
- [x] NRand
- [x] ExpRand
- [x] TExpRand
- [x] CoinGate
- [ ] TWindex
- [x] WhiteNoise
- [x] BrownNoise
- [x] PinkNoise
- [x] ClipNoise
- [x] GrayNoise
- [x] Crackle
- [x] Logistic
- [ ] Rossler
- [x] LFNoise0
- [x] LFNoise1
- [x] LFNoise2
- [x] LFClipNoise
- [x] LFDNoise0
- [x] LFDNoise1
- [x] LFDNoise3
- [x] LFDClipNoise
- [ ] Hasher
- [ ] MantissaMask
- [x] Dust
- [x] Dust2
- [ ] LinCong

#### Osc.sc
- [ ] Osc
- [x] SinOsc
- [x] SinOscFB
- [ ] OscN
- [ ] VOsc
- [ ] VOsc3
- [ ] COsc
- [ ] Formant
- [x] LFSaw
- [x] LFPar
- [x] LFCub
- [x] LFTri
- [x] LFGauss
- [x] LFPulse
- [x] VarSaw
- [x] Impulse
- [x] SyncSaw
- [ ] Index
- [ ] WrapIndex
- [ ] IndexInBetween
- [ ] DetectIndex
- [ ] Shaper
- [ ] IndexL
- [ ] DegreeToKey
- [x] Select
- [x] _SelectX_
- [x] _LinSelectX_
- [x] _SelectXFocus_
- [ ] Vibrato
- [ ] TChoose
- [ ] TWChoose

#### PSinGrain.sc
- [ ] PSinGrain

#### Pan.sc
- [x] Pan2
- [ ] LinPan2
- [ ] Pan4
- [x] Balance2
- [ ] Rotate2
- [ ] PanB
- [ ] PanB2
- [ ] BiPanB2
- [ ] DecodeB2
- [ ] PanAz
- [x] XFade2
- [x] LinXFade2

#### PartConv.sc
- [ ] PartConv

#### PhysicalModel.sc
- [ ] Spring
- [ ] Ball
- [ ] TBall

#### PitchShift.sc
- [ ] PitchShift

#### Pluck.sc
- [ ] Pluck

#### Poll.sc
- [ ] Poll

#### Splay.sc
- [ ] Splay
- [ ] SplayAz
- [ ] SplayZ
- [ ] Please

#### SynthDef.sc
- [ ] SynthDef

#### SynthDefOld.sc
- [ ] SynthDefOld

#### SynthDesc.sc
- [ ] IODesc
- [ ] SynthDesc
- [ ] SynthDescLib
- [ ] AbstractMDPlugin
- [ ] TextArchiveMDPlugin

#### SystemSynthDefs.sc
- [ ] SystemSynthDefs

#### Trig.sc
- [x] Trig1
- [x] Trig
- [ ] SendTrig
- [ ] SendReply
- [ ] TDelay
- [x] Latch
- [x] Gate
- [x] PulseCount
- [x] Peak
- [x] RunningMin
- [x] RunningMax
- [x] Stepper
- [x] PulseDivider
- [x] SetResetFF
- [x] ToggleFF
- [x] ZeroCrossing
- [x] Timer
- [x] Sweep
- [x] Phasor
- [x] PeakFollower
- [ ] Pitch
- [x] InRange
- [ ] InRect
- [x] Fold
- [x] Clip
- [x] Wrap
- [ ] Schmidt
- [ ] ModDif
- [ ] MostChange
- [ ] LeastChange
- [ ] LastValue
- [ ] SendPeakRMS

#### UGen.sc
- [ ] UGen
- [ ] PureUGen
- [ ] MultiOutUGen
- [ ] PureMultiOutUGen
- [ ] OutputProxy
