## Command Format

| Byte # | Data     |
|--------|----------|
| 0      | Opcode   |
| 1      | Data MSB |
| 2      | Data LSB |

## Commands

### No-op
Opcode: `0x00`  
Data: Not used

### Change downlink period
Opcode: `0x11`  
Data: New downlink period, in ms