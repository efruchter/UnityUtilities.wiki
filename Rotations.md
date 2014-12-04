Point Model Forward Toward Target
========================
    model.forward = (target - model.position).normalized;
You can Slerp it for smoother turning.

LookToward Relative to Arbitrarily Defined Forward/Up Axes
==========================================================

    var targetRot = Quaternion.LookRotation((target - transform.position).normalized, Vector3.up);
    var diff =  Quaternion.Inverse (Quaternion.LookRotation (transform.forward, transform.up)) *
                Quaternion.LookRotation (transform.TransformDirection (forwardVect.normalized),
                transform.TransformDirection (upVector.normalized));
    transform.rotation = Quaternion.Slerp(transform.rotation, targetRot * Quaternion.Inverse(diff), slerpDelta);

This one is complex, but useful when working with models that have their axes defined in a way that does not work well with Unity's forward/up vect expectations.