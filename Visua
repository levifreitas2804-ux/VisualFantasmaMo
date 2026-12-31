using BepInEx;
using BepInEx.Unity.IL2CPP;
using HarmonyLib;
using UnityEngine;

namespace VisualFantasmaMod
{
    [BepInPlugin("com.usuario.visualfantasma", "Visual Fantasma Local", "1.0.0")]
    [BepInProcess("Among Us.exe")]
    public class VisualFantasmaPlugin : BasePlugin
    {
        public Harmony Harmony { get; } = new Harmony("com.usuario.visualfantasma");
        public override void Load() { Harmony.PatchAll(); }
    }

    [HarmonyPatch(typeof(PlayerPhysics), nameof(PlayerPhysics.FixedUpdate))]
    public static class FantasmaVisualPatch
    {
        public static void Postfix(PlayerPhysics __instance)
        {
            if (__instance.myPlayer == null || !__instance.myPlayer.AmOwner) return;
            if (__instance.myPlayer.Data != null && !__instance.myPlayer.Data.IsDead)
            {
                __instance.myPlayer.SetHatAndVisorAlpha(0.35f);
                if (__instance.myPlayer.cosmetics?.currentBodySprite?.BodySprite != null)
                {
                    var r = __instance.myPlayer.cosmetics.currentBodySprite.BodySprite;
                    r.color = new Color(r.color.r, r.color.g, r.color.b, 0.35f);
                }
            }
        }
    }
}
