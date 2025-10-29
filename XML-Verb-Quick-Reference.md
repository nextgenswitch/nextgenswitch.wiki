# XML Verb Quick Reference

The core verbs executed by NextGenSwitch during a call: `<Say>`, `<Play>`, `<Gather>`, `<Dial>`, `<Record>`. Control verbs include `<Hangup>`, `<Pause>`, `<Redirect>`, `<Bridge>`, `<Leave>`.

## Say
Reads text to the caller; supports `loop`.
```xml
<Response><Say loop="2">This message repeats twice.</Say></Response>
```

## Play
Plays an audio file; supports `loop`.
```xml
<Response><Play loop="3">https://example.com/audio/connecting.mp3</Play></Response>
```

## Gather
Collects DTMF/speech input. Common attributes: `action`, `method`, `timeout`, `speechTimeout`, `numDigits`, `finishOnKey`, `actionOnEmptyResult`, `transcript`, `beep`, `speechProfile`, `input`.
```xml
<Response>
  <Gather action="https://example.com/process_input" method="POST" maxDigits="4" timeout="10">
    <Say>Please enter your 4-digit PIN.</Say>
  </Gather>
</Response>
```

## Dial
Connects the call to a number/queue/SIP; supports `callerId`, `answerOnBridge`, `record`, `statusCallback`, and more.
```xml
<Response>
  <Dial to="+1234567890" answerOnBridge="true" record="record-from-answer">
    <Play>https://example.com/audio/connecting.mp3</Play>
  </Dial>
</Response>
```

## Record
Records the caller; supports `action`, `method`, `timeout`, `finishOnKey`, `beep`, `transcribe`, `trim`.
```xml
<Response>
  <Record action="https://example.com/handle_recording" method="POST" timeout="5" finishOnKey="#" beep="true" />
</Response>
```

## Hangup / Pause / Redirect / Bridge / Leave
Control flow with these verbs as needed.
