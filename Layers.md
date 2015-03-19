Testing Against a Mask
----------------------

    public static bool InMask(int layer, LayerMask combinedMask)
    {
        return ((1 << layer) & combinedMask.value) != 0;
    }