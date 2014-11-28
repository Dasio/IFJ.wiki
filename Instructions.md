## PUSH var

## POP dst, src

## POP I_1
Value from top of the stack, stores to I_1

## CALL TapeIndex, locals_count
- StackAppendBasePointer (posunie sa o jedno dole)
- BasePointer := StackPointer (index)
- StackAppendInstructionPointer
- StackPointer += locals_count (cyklom sa appendne locals_count neinicializovane premenne)

## RETURN frame_size
PreCondition: One variable pushed as space for return value
- IP := [BP + 1]; (hodnotu)
- BP := [BP];
- PopMore(frame_size) (frame_size = args_count + loc_count + 2)

## ADD dst, src1, src2
dst je index (lok alebo globalny), ulozenie cez AtSet
Ak je na vrchole zasobniku, tak dst ...
SP := SP + 1;

## SP_INCREMENT count
## SP_DECREMENT count